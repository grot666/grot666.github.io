---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第5篇：ownerReferences、finalizer 与删除"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "finalizer"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 5
description: "删除请求先写上 deletionTimestamp。finalizer 不清空，对象就一直停在 Terminating；子对象跟着删还是留下，由级联策略决定。"
---

## 学习目标

- 能说明 `ownerReferences` 表达的是归属，不是“这个对象由谁最近修改”。
- 能区分 foreground、background、orphan 三种级联删除，并说出默认是哪一种。
- 能解释对象为何停在 Terminating：`deletionTimestamp` 已经写下，`finalizers` 还没清空。
- 能在 kind 里把一个 ConfigMap 卡在删除中，再摘掉 finalizer 让它消失；也能用 `--cascade=orphan` 留下 Deployment 的 Pod。

## 前置知识

第 1 篇看到删掉 Pod 后 ReplicaSet 会补一个新的。那个 Pod 上有指向 ReplicaSet 的 `ownerReferences`。第 2 篇的 `uid` 在这里会再次出现：owner 引用里写的是名字和 uid，不是 resourceVersion。本篇不重复 reconcile 循环本身。

## 引子

执行 `kubectl delete` 后，`kubectl get` 仍能看到对象，状态还是 Terminating。再删一次也没有变化，因此很容易误以为 API Server 丢了删除请求，甚至去重启控制器。

事实上，删除请求已经生效：API Server 写入了 `.metadata.deletionTimestamp`，返回 202，并让对象进入终止状态。只要 `metadata.finalizers` 不为空，对象就不会从存储中消失。控制器需要先完成清理，再移除自己的 finalizer；如果一直没有人移除，对象就会一直可见。

## 正文

### ownerReferences 把父子关系写在子对象上

依赖对象通过 `metadata.ownerReferences` 指向所有者。一个有效引用包含所有者的名称和 uid，而且所有者与依赖对象位于同一个命名空间。ReplicaSet、DaemonSet、Deployment、Job、CronJob 和 ReplicationController 等内置控制器会自动填写这个字段。

引用里还有 `blockOwnerDeletion`。它决定这个依赖对象能不能挡住所有者被垃圾回收删掉。控制器（例如 Deployment 控制器）在设置 ownerReferences 时，Kubernetes 会把这个字段设为 true。

所以，要判断“谁拥有谁”，应查看子对象，而不是去父对象里找 children 列表。父对象被删除后，垃圾回收器会根据这些引用决定子对象的去向。如果引用中的 uid 对不上，这条引用就是悬空的；同名的新对象不会自动接管旧对象的子资源。

### 三种级联，默认是 background

官方垃圾回收文档把级联分成三种。

**Foreground。** 所有者先进入“删除进行中”：API Server 写入 `deletionTimestamp`，并为 `metadata.finalizers` 添加 `foregroundDeletion`，此时对象仍然可见。垃圾回收器先删除它已知且 `blockOwnerDeletion=true` 的依赖对象，再删除所有者。文档还强调，在 foreground 删除期间，只有 `blockOwnerDeletion=true` 且仍存在于垃圾回收器缓存中的依赖对象，才能阻止所有者删除。

**Background。** API Server 立刻删除所有者，垃圾回收控制器在后台清理依赖。这是默认行为。即使你不写 `--cascade`，也是 background，除非你显式指定 foreground 或 orphan。

**Orphan。** 留下的依赖叫做孤儿。默认是删除依赖；要改这个行为，需要把删除策略设成 orphan。所有者被删之后，控制器不再处理这些依赖。

kubectl 的对应命令写在级联删除任务文档里：

```bash
kubectl delete deployment nginx-deployment --cascade=foreground
kubectl delete deployment nginx-deployment --cascade=background
kubectl delete deployment nginx-deployment --cascade=orphan
```

所有者页面还说明：foreground 或 orphan 模式下，Kubernetes 会给所有者添加相应的 finalizer。foreground 使用 `foreground` finalizer，以确保先删除 `blockOwnerDeletion=true` 的依赖；orphan 使用 `orphan` finalizer，以便删除所有者后保留依赖。不过，垃圾回收文档把 foreground 的名称写成 `foregroundDeletion`，与另一篇页面的用词不完全一致。实验时应以对象 YAML 中实际出现的字符串为准，不要只记其中一个名称。

```mermaid
flowchart TD
  A[delete 请求] --> B[写入 deletionTimestamp]
  B --> C{级联策略}
  C -->|background 默认| D[所有者先消失，后台删依赖]
  C -->|foreground| E[先删挡住删除的依赖，再删所有者]
  C -->|orphan| F[所有者消失，依赖留下]
  B --> G{自定义 finalizer 还在?}
  G -->|是| H[对象保持可见，Terminating]
  G -->|否| I[从 API 中消失]
```

图中的自定义 finalizer 和级联删除使用的 finalizer 都存放在同一个列表中。只要还有一项未被移除，对象就不会消失。

### finalizer 是删除门槛，不是注解

[Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/) 的定义是：一个带名字的键，告诉 Kubernetes 在彻底删除之前先满足某些条件。列表不清空，对象就不删除。

PersistentVolume 的例子写在所有者文档里：卷仍被 Pod 使用时带着 `kubernetes.io/pv-protection`。删除不会立刻发生，卷停在 Terminating，直到不再绑定 Pod、finalizer 被清掉。

控制器正确的顺序是：

1. 看见 `deletionTimestamp` 非空。
2. 做自己的清理：删云上的资源、摘掉自己创建的子对象、写完必须写的外部状态。
3. 从 `finalizers` 里去掉自己的那个键。
4. 列表空了之后，API Server 才真正删除。

不要在清理完成前移除 finalizer。对象卡在删除状态时，文档也不建议为了让删除继续而直接手工移除它；finalizer 通常有明确用途，强行删除可能留下外部资源或仍被引用的数据。排障时，应先找到负责移除它的控制器，确认控制器为什么没有运行。只有已经完成清理，并确定控制器不会再处理这个对象时，才考虑手动移除。

第 1 篇提到“Pod 处于 Terminating 时，副本数可能短暂偏高”，也是这个机制造成的：旧 Pod 已有 `deletionTimestamp`，新 Pod 又已经创建，两者同时可见。如果 ReplicaSet 把正在终止的 Pod 算作现役副本，就会延后补建；如果不算，实际可见总数就会暂时高于期望值。看到短暂偏高，不能直接判定控制器出错。

### 和 reconcile 的关系

删除并不是需要单独捕获的边沿事件。对象仍然存在，只是多了 `deletionTimestamp` 和 finalizer。控制器每次 reconcile 仍执行同一套逻辑：若 `deletionTimestamp` 为空，就使实际状态收敛到期望状态；若不为空，就完成清理并移除自己的 finalizer。这个过程必须幂等：重复清理不能删掉不该删除的东西，重复移除 finalizer 也不能导致错误退出。

第 8 篇的最小控制器会加一个 finalizer。本篇先用手把这个状态走一遍，避免到第 8 篇才第一次看见 Terminating。

### 删不掉时先读三行

Terminating 的对象，排障只看三行 yaml，不要先看事件。

```bash
kubectl get configmap hold -o jsonpath='ts={.metadata.deletionTimestamp}{"\n"}fin={.metadata.finalizers}{"\n"}uid={.metadata.uid}{"\n"}'
```

如果 `deletionTimestamp` 为空，说明删除请求没有生效，应检查 RBAC 和准入控制，而不是 finalizer。如果时间戳已经存在、finalizers 为空，而对象短暂仍可见，通常再执行一次 get 就会得到 NotFound。如果时间戳存在且 finalizers 非空，finalizer 名称就是排查线索：`demo.example.com/hold` 这类自定义键应追查由哪个控制器添加；`kubernetes.io/pv-protection` 这类内置键则应检查文档对应的前提，例如卷是否仍被 Pod 绑定。

uid 用来确认当前看到的是否还是原对象。若对象删除后立即重建了同名 ConfigMap，而你实际看到的是新对象，它自然不会有 `deletionTimestamp`。名称相同并不代表旧对象删除失败。

Namespace 卡在 Terminating 时，同样先列出命名空间里带 finalizer 的对象。Namespace 自己的 finalizer 往往在等这些对象先走。从 Namespace 入手清空 finalizer，会把还没清理的对象从 API 里抹掉，外部资源仍然在。本篇的 ConfigMap 实验就是这个过程的缩小版。把三行输出贴进笔记，比贴一整份 yaml 更有用：时间、finalizer 名单、uid。其余字段通常和“为什么删不掉”无关。

如果抓不到 foreground 的可见窗口，不要反复删除生产对象，在 kind 中多建一个 Deployment 即可。窗口很短通常意味着依赖较少、控制器工作正常，并不代表 foreground 未生效。实验 1 的自定义 finalizer 才是稳定复现对象卡住的方式。建议先用它理解机制，再通过内置控制器观察级联删除，不要把两类现象混在一次删除中，否则笔记会很难与文档对应。

## 动手实验

```bash
kind create cluster --name controller-demo 2>/dev/null || true
kubectl create configmap hold --from-literal=k=v
```

### 实验 1：finalizer 把删除卡住

```bash
kubectl patch configmap hold --type=merge -p '{"metadata":{"finalizers":["demo.example.com/hold"]}}'
kubectl delete configmap hold --wait=false
kubectl get configmap hold -o jsonpath='ts={.metadata.deletionTimestamp}{"\n"}finalizers={.metadata.finalizers}{"\n"}'
```

预期：对象还在。`deletionTimestamp` 是一个时间字符串，不是空。`finalizers` 里有 `demo.example.com/hold`。`kubectl delete` 再执行一次不会让它消失。

确认没有别的清理要做之后，摘掉 finalizer：

```bash
kubectl patch configmap hold --type=json -p '[{"op":"remove","path":"/metadata/finalizers"}]'
kubectl get configmap hold
```

预期：第二次 get 是 NotFound。这就是“列表空了，删除完成”。生产环境不要把这个 patch 当成常规修复手段。

### 实验 2：orphan 留下 Pod

```bash
kubectl create deployment orphan-demo --image=nginx:1.27 --replicas=1
kubectl rollout status deployment/orphan-demo
kubectl delete deployment orphan-demo --cascade=orphan
kubectl get rs,pods -l app=orphan-demo
```

预期：Deployment 不见了，ReplicaSet 和 Pod 还在。再看 owner：

```bash
kubectl get pods -l app=orphan-demo -o jsonpath='{range .items[*]}{.metadata.name} owners={.metadata.ownerReferences}{"\n"}{end}'
```

把这一行原样记下来。所有者文档说 orphan 策略下控制器在删除所有者之后忽略依赖；引用字段本身是否被清掉，以这次输出为准。不要根据别的集群的记忆改笔记。

对照：再创建一个 Deployment，用不带 `--cascade` 的 delete。默认是 background。等几秒，Pod 应该消失。若立刻 get 还能看到，先看它是不是 Terminating，而不是 orphan。

### 实验 3：foreground 的可见窗口

```bash
kubectl create deployment fg-demo --image=nginx:1.27 --replicas=1
kubectl delete deployment fg-demo --cascade=foreground --wait=false
kubectl get deployment fg-demo -o jsonpath='ts={.metadata.deletionTimestamp} fin={.metadata.finalizers}{"\n"}' || true
```

预期有两种情况：对象仍可读取，此时 `deletionTimestamp` 非空，finalizers 中有 foreground 相关项；或者删除已经完成，get 直接返回 NotFound。kind 环境中的这个窗口可能很短。抓不到就重试一次，不要为了看到结果而修改预期。如果抓到了，应记录 finalizer 的原始字符串，并与前面两篇文档的用词对照。

### 清理

```bash
kubectl delete rs,pods -l app=orphan-demo --ignore-not-found
kubectl delete deployment fg-demo --ignore-not-found
```

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 对象一直 Terminating | finalizer 还在，负责摘它的控制器没运行或清理失败 | 看 `metadata.finalizers` 的名字，查对应控制器日志。确认清理已完成再考虑手工摘除 |
| 删了 Deployment，Pod 还在且继续跑 | 用了 `--cascade=orphan`，或删除被拒绝后你以为删掉了 | `kubectl get deploy` 确认所有者真的没了；再决定是否删除留下的 Pod |
| 删了 Namespace，里面的 CR 过很久还在 | 命名空间级对象也带着 finalizer，Namespace 自己也在等 | 先列出走不掉的对象和它们的 finalizer，不要直接删 Namespace 的 finalizer |
| foreground 删除时所有者迟迟不消失 | 还有 `blockOwnerDeletion=true` 的依赖，或垃圾回收控制器缓存里还看得到它们 | 列出 ownerReferences 指向它的对象，看谁没删掉 |
| 同名对象重建后，旧 Pod 被新 ReplicaSet 收养 | 一般不会。引用里有 uid | 若发生了，先核对 uid 是否真的相同。不同 uid 不应被内置 GC 当成同一个所有者 |

## 自测题

1. `kubectl delete` 已经返回，对象为什么还能 get 到？
2. 不写 `--cascade` 时，Deployment 的 Pod 默认会被删掉还是留下？
3. 为什么不建议见到 Terminating 就清空 finalizers？
4. ownerReferences 为什么要带 uid，只写名字不够吗？

<details markdown="1"><summary>答案</summary>

1. 删除请求已经写上 `deletionTimestamp`。finalizers 非空时对象必须保持可见，直到列表被清空。
2. 默认是 background 级联：所有者很快消失，依赖在后台被删除，而不是留下。留下要显式 `--cascade=orphan`。
3. finalizer 表示清理还没完成。强行摘掉会留下外部资源或仍被引用的对象。先找到应该执行清理的控制器。
4. 名字可以重建。uid 标识这一份对象。新的同名对象不应继承旧对象的孩子，否则会误删或误收养。

</details>

## 延伸阅读与参考资料

- [Owners and Dependents](https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/)：ownerReferences、`blockOwnerDeletion`，以及 foreground / orphan finalizer 的作用。
- [Garbage Collection](https://kubernetes.io/docs/concepts/architecture/garbage-collection/)：foreground、background、orphan；默认是 background；foreground 时 finalizer 名为 `foregroundDeletion`。
- [Cascading deletion](https://kubernetes.io/docs/tasks/administer-cluster/use-cascading-deletion/)：`--cascade=foreground|background|orphan`。
- [Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/)：列表非空则对象不删除；不要随便手工摘除。

## 下一篇预告

下一篇看同一份对象上的多个写入者：Server-Side Apply 用 field manager 记住每个字段归谁，冲突时请求会被拒绝，而不是静默覆盖。
