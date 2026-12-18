---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第1篇：声明式 API 与 reconcile 循环"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "reconcile"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 1
description: "用 ReplicaSet 被删掉的 Pod 讲清期望状态、实际状态，以及控制器为什么必须按当前状态幂等地 reconcile。"
---

## 学习目标

读完本文并完成实验后，你将能够：

- 指出一个对象里哪一段是期望状态（desired state），哪一段是实际状态（observed state），以及这两段分别由谁来写。
- 解释“删掉一个 Pod 又长出来”并不是控制器记住了删除事件，而是它又看了一眼当前数量。
- 说出 level-triggered 和 edge-triggered 的差别，并说明控制器崩溃重启后为什么还能继续工作。
- 判断一段 reconcile 伪代码是否幂等：同样的集群状态被处理两次，结果是否仍然正确。
- 在 kind 里复现两件事：删 Pod 后被补回；直接改 Deployment 拥有的 ReplicaSet 副本数后被改回去。

## 前置知识

你已经在 [Learning Notes on Kubernetes](/2024/01/09/k8s.html) 里接触过 Pod、Deployment、Service 这几个名字。本篇不重复“Pod 是什么”，只回答一个更底层的问题：这些对象被写进 API Server 之后，谁在负责让集群真的变成那样。

本篇实验用 Kubernetes 1.36 到 1.38 都能做。写作时最新稳定版是 1.38.0（2026-12-16 发布）。这一篇里的 reconcile 行为在这几个小版本之间没有变化。

## 引子

把副本数设为 2，再删掉其中一个 Pod。几秒后，集群里又会出现两个 Running 的 Pod。排障时，人们常把它简化成一句话：控制器“收到了删除事件，于是新建了一个 Pod”。

这个说法只在控制器一直在线、事件也没有遗漏时看起来合理，却解释不了下面几种情况：

- 控制器进程刚好重启，删除发生在它还没连上 API Server 的那几秒。
- watch 长连接断了，这条删除通知没有送到。
- 你不是删 Pod，而是把一个本该有的 Pod 从来就没创建出来。

这些情况里，并不一定有可供消费的“删除事件”，但实现正确的 ReplicaSet 控制器仍会把 Pod 补回 2 个。因为它比较的不是事件，而是两份状态。

## 正文

### 期望状态写在 spec，实际状态写在 status

Kubernetes 对象把“你想要什么”和“系统现在看到什么”分开记录。按照官方定义，带有 `spec` 的对象由你声明期望特征；`status` 则记录对象的当前状态，由 Kubernetes 系统及其组件填写和更新。

[对象模型](https://kubernetes.io/docs/concepts/overview/working-with-objects/)中的这项划分，也界定了谁应该写什么：人或 GitOps 控制器负责修改 `spec`；工作负载控制器负责更新 `status`，并通过创建或删除其他对象来实现 `spec`。如果把实际观测到的 `status` 写进 Git，就会把一份随时可能过期的快照当成期望。后面讨论 Argo CD 时还会反复遇到这个边界，此处先记住：Git 中保存的应是 `spec`。

控制器文档对这一循环的概括很简洁：控制器持续观察集群状态，在需要时亲自操作或请求其他组件操作，使当前状态逐步接近期望状态。对象的 `spec` 记录期望状态，对应的控制器负责向这个目标靠拢。

以 ReplicaSet 为例，与副本数量有关的期望状态就是 `.spec.replicas`。官方定义说，ReplicaSet 负责在任意时刻维持一组稳定运行的 Pod 副本；你通过 `.spec.replicas` 指定应同时运行多少个，控制器则会创建或删除 Pod，使实际数量符合这一设置。

### 先看水位，不看边沿

可以把它理解成空调（只借用这一次类比）。期望温度是 22°C，控制器读取当前温度：低于 22°C 就加热，高于 22°C 就制冷。它不需要记录“14:03 有人打开了窗户”。无论窗户有没有开过、传感器有没有短暂断开、控制器有没有重启，下一步都一样：重新读取当前温度。

这种“每次都根据当前状态做决定”的方式叫 level-triggered（电平触发）。与之相对，edge-triggered（边沿触发）只在状态发生变化的那一刻执行动作；一旦漏掉某次变化，系统就缺少了判断依据。

Kubernetes 控制器文档没有使用 level-triggered 这个术语，但描述的正是这种机制：观察状态，并让当前状态接近期望状态。Job 控制器就是文档中的例子：Job 创建后，期望结果是任务完成。控制器判断时看的是 Job 当前的状态，而不是创建请求是否仍在消息队列中。

因此，控制器重启并不会让系统失控。它重新启动后，会重新 list 自己关心的对象，再逐个 reconcile。只要执行动作是幂等的，遗漏的事件就不会留下永久性的状态缺口。

```mermaid
flowchart TD
  A[读取 spec：期望] --> B[读取集群：实际]
  B --> C{一致?}
  C -->|是| D[本轮结束，等待下一次触发]
  C -->|否| E[做一次把实际推向期望的动作]
  E --> B
```

这张图里没有“事件种类”这个分支。删除、扩容、控制器刚启动，进的是同一个比较。

### 幂等：同一份状态处理两次，结果必须相同

不幂等的写法往往长这样：

```text
如果 Pod 数量小于期望:
    创建一个 Pod
```

这段逻辑乍看合理，但 reconcile 可能执行多次，例如 informer 重放、leader 切换，或工作队列把同一个 key 入队了两次。第一次调用已经创建 Pod，但本地计数尚未更新；第二次调用若再次创建，就会让副本数超过期望。

幂等的写法先算差额，再只补差额：

```text
缺少 = 期望副本数 - 当前非终止 Pod 数
如果 缺少 > 0:
    创建 缺少 个 Pod
如果 缺少 < 0:
    删除多出来的 Pod
```

第二次进入时，如果当前数量已经等于期望，差额就是 0，函数无需操作，这就是幂等。ReplicaSet 文档所说的“创建或删除 Pod 以对齐 `.spec.replicas`”，指的是这种按实际差额进行的对齐，而不是“每收到一次删除事件就无条件新建一个”。

还有一个容易忽略的细节：Pod 进入 Terminating 后，对象短时间内仍然存在。如果控制器把这个“正在删除的 Pod”计入现役数量，可能误以为数量已经足够；如果不计入，又可能过早创建新 Pod。官方 ReplicaSet 说明也指出，缩容或删除 Pod 需要时间，因此总数可能短暂高于 `.spec.replicas`。可见，“当前有多少个”本身也需要明确计算规则。这里先将它记在排障表中，第 5 篇再结合删除与 finalizer 详细说明。

### Deployment 不直接数 Pod

日常操作通常面对的是 Deployment，而不是 ReplicaSet。按照文档，Deployment 为 Pod 和 ReplicaSet 提供声明式更新；除非需要自行编排更新，否则应使用 Deployment 描述应用，不要直接管理 ReplicaSet。Deployment 文档也明确提醒：不要手动管理 Deployment 所拥有的 ReplicaSet。

这两级控制器各看各的期望：

| 控制器 | 它读的期望 | 它对齐的实际 |
|---|---|---|
| Deployment | Deployment 的 `.spec.replicas` 和 Pod 模板 | 它名下 ReplicaSet 的副本数，以及滚动更新时新旧 ReplicaSet 的交替 |
| ReplicaSet | ReplicaSet 的 `.spec.replicas` 和标签选择器 | 匹配标签且归它所有的 Pod 数量 |

如果只修改 Deployment 的副本数，Deployment 控制器会先更新 ReplicaSet 的 `spec`，再由 ReplicaSet 控制器调整 Pod。仅仅缩放 Deployment 不会触发滚动更新；文档明确说明，这类缩放操作不会触发 rollout。更换镜像会改变 Pod 模板，走的则是另一条处理路径。

因此，要观察“手动改副本数后又被改回去”，应该修改 **ReplicaSet**，而不是 Deployment。修改 Deployment 的 `.spec.replicas` 是在改变期望本身，控制器会让集群符合新的期望，而不会把它改回原值。

## 动手实验

环境：WSL2（Ubuntu）里的 bash，Docker Desktop 提供 Docker。下面用 [kind](https://kind.sigs.k8s.io/)。节点镜像不锁定小版本；做完后用 `kubectl version` 看服务端版本，确认它落在 1.36–1.38。若 kind 默认节点更高或更低，本篇两个现象仍然成立，但不要把输出里的版本号抄进笔记当成基准。

### 准备

```bash
kind create cluster --name controller-demo
kubectl version
kubectl create deployment nginx --image=nginx:1.27 --replicas=2
kubectl rollout status deployment/nginx
kubectl get deploy,rs,pods -l app=nginx
```

预期：1 个 Deployment，1 个 ReplicaSet，2 个 Pod 为 Running。ReplicaSet 的名字带有 Pod 模板哈希后缀，每次集群不同，不要写死。

### 实验 1：删掉 Pod

```bash
kubectl get pods -l app=nginx -w
```

另开一个终端：

```bash
POD=$(kubectl get pod -l app=nginx -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD" --wait=false
```

预期结果是：旧 Pod 先进入 Terminating，随后出现一个新 Pod，最终仍有 2 个 Running Pod。watch 中不一定能看到“控制器已经确认删除事件”这一过程，你观察到的是最终结果：Pod 数量回到了 `.spec.replicas`。

对照：如果对象没有控制器，删除就是真的没了。可以建一个裸 Pod 再删掉，它不会回来。

```bash
kubectl run orphan --image=nginx:1.27 --restart=Never
kubectl delete pod orphan
kubectl get pod orphan
```

预期：`NotFound`。没有 ReplicaSet 在看“名为 orphan 的 Pod 应该存在”。

### 实验 2：改 ReplicaSet 的副本数，看 Deployment 把它拉回去

先确认 Deployment 的期望是 2，再把 **ReplicaSet** 扩到 5。

```bash
RS=$(kubectl get rs -l app=nginx -o jsonpath='{.items[0].metadata.name}')
kubectl scale "rs/$RS" --replicas=5
sleep 3
kubectl get deploy nginx -o jsonpath='replicas={.spec.replicas}{"\n"}'
kubectl get rs "$RS" -o jsonpath='replicas={.spec.replicas} ready={.status.readyReplicas}{"\n"}'
```

预期：Deployment 的 `.spec.replicas` 仍是 2。ReplicaSet 的 `.spec.replicas` 会回到 2，而不是停在 5。中间可能闪过大于 2 的 Pod 数，那是第 1 节说的短暂超额，等 Terminating 结束应回到 2。

这就是所谓的“改回去”：你修改了下一层对象的期望，而上一层控制器认为这不符合自己的期望，因此会再次写回。

如果你执行的是 `kubectl scale deployment/nginx --replicas=5`，那是在修改期望。结果应稳定在 5，控制器不会改回 2。两种命令都跑一遍，把输出留在笔记里。

### 清理

```bash
kind delete cluster --name controller-demo
```

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 删掉 Pod 后没有新 Pod | 这个 Pod 没有上层控制器，或标签不再匹配 ReplicaSet 的选择器 | `kubectl get pod -o yaml` 看 `ownerReferences`；核对 Pod 标签和 ReplicaSet 的 `selector` |
| 把 Deployment 扩到 5，又“自动变回 2” | 同时有人（或另一套 GitOps）在写这个 Deployment 的 spec | `kubectl get deploy -o yaml` 看 `managedFields`，确认是谁在写 `.spec.replicas`。字段归属到第 6 篇再展开 |
| 直接 `scale` ReplicaSet 之后副本数自己变回 Deployment 的数字 | 正常。Deployment 控制器在对齐自己的期望 | 要改副本数，改 Deployment，不要改它拥有的 ReplicaSet |
| 副本数在两个值之间来回跳 | 两个写入者在争同一份期望，或者 reconcile 不幂等 | 先停掉其中一个控制器再观察。不要同时让两套自动化写同一个 Deployment |
| 删除后 Pod 总数短时间大于期望 | 旧 Pod 还在 Terminating，新 Pod 已经创建 | 等旧 Pod 消失再判断，不要在这一两秒里下结论 |

## 自测题

1. `status` 里的字段为什么不应该提交进 Git，当作下一轮期望？
2. 控制器在处理到一半时崩溃，重启后为什么通常不需要重放崩溃前的事件？
3. “Pod 数量不够就创建一个”为什么在 reconcile 被调用两次时会多创 Pod？
4. 想观察“副本数被改回去”，应该 `kubectl scale` Deployment 还是它名下的 ReplicaSet？为什么？

<details markdown="1"><summary>答案</summary>

1. `status` 是系统填的当前状态，会过期。期望写在 `spec`。把 status 提交进 Git，等于用一份观测结果覆盖期望。
2. 因为它按当前状态做 level-triggered 的比较：醒来后重新读取 spec 和集群里的实际对象，再决定要不要动作。前提是这个动作幂等。
3. 第一次调用已经创建了 Pod，第二次如果仍用过期的“数量不够”判断，就会再创建一个。幂等写法每次都用最新数量计算差额。
4. scale ReplicaSet。Deployment 的 `.spec.replicas` 才是你声明的期望；改它是换期望，不是触发“改回”。Deployment 控制器会把名下 ReplicaSet 的副本数写回 Deployment 的期望。

</details>

## 延伸阅读与参考资料

下面几份是本篇结论对应的原文，写作时都打开核对过。

- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)：控制器是观察集群状态的控制循环，把当前状态推向 `spec` 里的期望。
- [Objects In Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/)：`spec` 由你写下，`status` 由系统更新。
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)：用 `.spec.replicas` 表示应维持的 Pod 数量。
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)：不要管理 Deployment 所拥有的 ReplicaSet；缩放 Deployment 本身不会触发 rollout。
- [Kubernetes v1.38 发布说明](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)：本系列写作时的最新稳定版。1.36 与 1.37 仍在维护窗口内。

## 下一篇预告

下一篇打开同一个 Deployment 的完整 JSON，分清 `metadata.generation`、`resourceVersion` 和 `uid`，再用一次 raw watch 看控制器到底是怎样“看见”变化的。
