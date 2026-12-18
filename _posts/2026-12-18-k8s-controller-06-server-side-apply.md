---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第6篇：Server-Side Apply 与 field manager"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "server-side-apply"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 6
description: "字段有归属。另一个 field manager 来改同一字段时，Server-Side Apply 会拒绝，而不是让后写入的人静默获胜。"
---

## 学习目标

- 能解释 field manager 是一条写入流程的名字，不是用户账号。
- 能说清冲突是什么：一次 Apply 要改的字段，另一个 manager 也声明自己在管。
- 能对比 client-side apply 的 `last-applied-configuration` 注解和 Server-Side Apply 的 `managedFields`。
- 能在 kind 里用两个 `--field-manager` 制造冲突，再用 `--force-conflicts` 看所有权转移。
- 能说明为什么超大对象用 client-side apply 会先撞上注解上限，以及怎样验证你集群上的报错原文。

## 前置知识

第 4 篇约定由人修改 spec、由控制器修改 status，并避免用整个对象覆盖已有状态。但多个客户端同时写 spec 时，仅有这项约定还不够：如果两条流程都有权修改 `spec.replicas`，后一次写入就可能覆盖前一次，而 Git 和控制器都认为自己的值是正确的。本篇介绍 API Server 如何记录“某个字段由谁管理”。

## 引子

假设流水线通过 `kubectl apply` 维护一份 ConfigMap，平台控制器也在修改同一个键。第二天，这个键的值开始在两个内容之间来回变化，但 Git 中没有对应提交。查看 `kubectl get -o yaml` 会发现 `metadata.managedFields` 中有两个 manager。没有这项信息时，问题很容易被笼统地归因于“集群不稳定”。

Server-Side Apply 会让这种来回覆盖变成一次明确的冲突拒绝：Apply 试图修改另一个 manager 声明管理的字段。请求失败后，字段值保持不变；只有使用 `--force-conflicts` 明确转移所有权，或者改为写入对方没有声明的字段，请求才能继续。

## 正文

### manager 是流程，不是账号

文档将 manager 定义为一条修改对象的工作流。Server-Side Apply 必须带 `fieldManager` 查询参数；普通更新虽然不是 Apply，也可能从 User-Agent 推断 manager。kubectl 中，这个名称通过 `--field-manager` 指定；如果不传，kubectl 会使用默认名称。如果两条流水线都使用默认值，API Server 会把它们视为同一个 manager，冲突检测也就失去作用。

manager 名称应区分工作流，例如 `gitops-prod`、`scale-controller`，而不是区分某一次具体请求。同一条流水线每次 Apply 都应使用固定名称，这样它才能继续修改自己拥有的字段，而不会被识别成另一个写入者。

字段归属信息保存在 `.metadata.managedFields` 中。该字段由 API Server 维护，不应手工更新。普通 update 或非 Server-Side Apply 的 patch 确实可能改动它，但文档强烈不建议这样做，只有在服务端记录已经不一致时才可能需要干预。即使把 `managedFields` 写进 Git，下一次 Apply 仍会依据 API Server 中的记录判断冲突。

排查时不能只看 manager 名称。一条管理记录还包括 `manager`、`operation`、`apiVersion`、`fieldsType: FieldsV1`，以及 `fieldsV1` 中的字段集合。`operation` 只有两种：如果最后一次修改这些字段的请求是 Server-Side Apply patch，值为 `Apply`；否则为 `Update`。`kubectl edit`、`kubectl patch` 等普通写入通常记为 `Update`，其 manager 往往根据 User-Agent 推断，并不是 `--field-manager` 指定的名称。应先区分这两种 operation，再定位对应工作流。

### 冲突只发生在双方都声称拥有、且值不同的字段

文档对冲突的判断很明确：只有当字段值不同，而且该字段由另一个 manager 管理时，才会产生冲突。如果两个 Apply 将同一字段写成相同值，它们会共享该字段的所有权；之后任意一方若要改变这个值，就会冲突。因此，“两个客户端都在更新对象”不代表一定冲突：一个只写 `data.color`、另一个只写 `data.count`，可以和平共存；双方都写 `data.color: blue` 也可以，直到有人尝试把 blue 改成其他值。

共享所有权也解释了为什么可能“昨天不报错，今天突然出现 409”：此前双方清单中的值一致，随后 Git 只修改了一边，另一边仍保留旧值，于是下一次 Apply 产生冲突。实验中 alice 写 blue、bob 写 red，二者值不同，所以第二条请求在未启用 force 时会失败。

kubectl 使用 `--force-conflicts` 处理冲突，对应 API 的 `force=true`。如果覆盖是有意为之，或 Apply 发起方是无法停下来等待人工处理的控制器，就可以重新发送 force 请求，使当前 manager 成为该字段的唯一管理者。force 不是默认行为，也不应添加到面向人工的每条流水线中。强制转移后，对方的下一次 Apply 反而会与当前 manager 冲突；所有权变了，争用并没有消失。

generation 仍按第 4 篇介绍的规则随 spec 变化。冲突请求被拒绝时，spec 没有改变，generation 也不应递增。HTTP 409 不表示“只写入了一部分”，而是整个 Apply 没有生效。

文档对控制器另有一句，和对人的流水线相反：控制器应当对自己拥有并管理的对象始终 force conflicts，因为它们通常无法停下来等人处理冲突。人提交的 Git 应当在冲突时失败，让人去看 `managedFields`。控制器如果在自己负责的 status 上被挡住又不告警，条件会停在旧的 observedGeneration。

### 清单里拿掉的字段，只有没人共有时才删

后续 Apply 不再包含某个字段时，Server-Side Apply 会检查是否还有其他 manager 管理它。如果没有，字段会从线上对象中删除；若该字段有默认值，则恢复为默认值。如果仍有其他 manager，这次 Apply 只会放弃当前 manager 的所有权，字段值继续由对方管理。因此，“从 YAML 中删除键，线上对象就一定删除它”只在当前 manager 是唯一所有者时成立。

这和 client-side apply 不是同一条路径。client-side 问的是“上次文件里有、这次没有”。server-side 问的是“还有没有别的 manager 声明这个字段”。

### 有的结构只能整块交接

文档将字段结构分为 atomic 和 granular。granular map 允许不同 manager 分别修改不同键；atomic map 则必须由一个 manager 整块替换。列表也类似：标为 atomic 时，整个列表作为一块被替换，同一时刻只能由一个 manager 管理；标为 set 或 map 时，不同 manager 可以分别管理其中的条目。如果实验 1 中 color 和 count 能分别由不同 manager 管理，说明当前版本的 ConfigMap `data` 按键划分。这个结论不能直接套用到 conditions 或其他类型。

因此所有权的粒度由类型定义，不由你这次 patch 里写了几个键决定。文档还提醒不要把类型从 atomic 改成 map、set 或 granular：改之前按整块记下的所有权，改完后不会因此产生你以为会有的冲突。

第 4 篇用 `--subresource=status` 写条件，避开了 spec。若控制器改用 Server-Side Apply 写 status，field manager 用控制器自己的名字，并且只声明它负责的 status 字段。文档同时注明：对那些收不到完整资源对象类型的子资源，Server-Side Apply 不能正确跟踪所有权，改过的字段可能没有被记下来。你这次 Apply 之后看 `managedFields` 里有没有对应字段，比凭记忆猜子资源的行为可靠。

Server-Side Apply 自 Kubernetes 1.22 起是 stable，相关 feature gate 已经移除，不能再关掉。本系列按 1.36、1.37、1.38 做实验即可，不需要额外打开特性。kubectl 不写 `--field-manager` 时，文档写明它会把 manager 设成 `kubectl`。两条流水线都用这个默认名，API Server 把它们当成同一个 manager，彼此之间不再报冲突。

### client-side apply 记的是上一份文件

不带 `--server-side` 的 `kubectl apply` 是 client-side apply。声明式对象管理文档写明：它会在对象上设置注解 `kubectl.kubernetes.io/last-applied-configuration`，内容是用来创建或更新对象的那份配置。下次 apply 用这份注解算出哪些字段从文件里删掉了，从而从线上对象清掉。

同一篇文档有一条警告：不要把 `kubectl apply` 和命令式的 `create`、`replace` 混用。`create` 和 `replace` 不会保留这条注解，apply 就无法再计算差异。

Server-Side Apply 文档直接对比了两者：相对 kubectl 管理的 last-applied 注解，Server-Side Apply 更偏声明式，它跟踪的是字段归哪个 manager，而不是用户上一次提交的整份状态。

因此：

| | client-side apply | Server-Side Apply |
|---|---|---|
| 记在哪里 | 注解里的整份旧配置 | `managedFields` 里的字段集合 |
| 谁和谁冲突 | 不按 manager 拒绝，后一次三方合并按注解计算 | 另一个 manager 拥有的字段会被拒绝 |
| 删除文件里的键 | 靠注解发现“上次有、这次没有” | 靠该 manager 不再声明这个字段 |
| 大对象 | 注解里要再存一整份配置 | 不把整份对象再抄进注解 |

### 注解有上限，过大的 CRD 可能先被 client-side apply 拒绝

last-applied 是 `metadata.annotations` 中的一项。如果注解整体过大，API Server 会拒绝对象。公开讨论中常见的报错是 `metadata.annotations: Too long: must have at most 262144 bytes`，但这句话并非 Server-Side Apply 文档的原文，本篇不将其表述为规范文本。实验方法是：对一份很大的 CRD 执行 **不带** `--server-side` 的 apply。如果报错指出 annotations 过长，可与 262144 字节的限制对照；如果实际文本不同，就记录当前集群返回的原文，不要强行改成本篇中的示例。

随后，将同一份 CRD 改用 `kubectl apply --server-side --field-manager=crd-install` 执行。Server-Side Apply 不依赖会膨胀的 last-applied 注解，因此许多 client-side apply 无法写入的 CRD 可以通过这种方式提交。如果 Server-Side Apply 仍然失败，就不是这条注解导致的，应检查 schema 与 NonStructural；这属于第 3 篇讨论的问题。

```mermaid
flowchart TD
  A[Apply 请求] --> B{带 field manager?}
  B -->|否 client-side| C[把整份配置写入 last-applied 注解]
  C --> D{注解是否超过对象限制}
  D -->|是| E[请求失败，对象未更新]
  D -->|否| F[按注解做三方合并]
  B -->|是 server-side| G{目标字段属于别人?}
  G -->|是且未 force| H[冲突，字段保持原样]
  G -->|否或 force| I[写入并更新 managedFields]
```

左边失败在对象大小，右边失败在字段所有权。不要把两者笼统概括成“apply 失败”。

## 动手实验

```bash
kind create cluster --name controller-demo 2>/dev/null || true
```

准备两份仅有一个键值不同的 ConfigMap，并分别保存为 `cm-a.yaml` 和 `cm-b.yaml`。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: owned
data:
  color: blue
```

`cm-b.yaml` 里把 `blue` 改成 `red`，名字仍是 `owned`。另外准备 `cm-count.yaml`，名字仍是 `owned`，但 `data` 里只有 `count: "1"`，不要写 `color`。

### 实验 1：共享、分键，然后冲突

先让两边写同一个值：

```bash
kubectl apply --server-side --field-manager=alice -f cm-a.yaml
kubectl apply --server-side --field-manager=bob -f cm-a.yaml
```

预期：两条都成功。值是 blue。`managedFields` 里 alice 和 bob 都会出现。这是共享所有权，不是冲突。

再让 bob 只声明另一个键。`cm-count.yaml` 不含 color，按文档，bob 会放弃自己对 color 的所有权；alice 仍拥有 color，所以 color 应留在对象上。count 由 bob 写入。

```bash
kubectl apply --server-side --field-manager=bob -f cm-count.yaml
kubectl get cm owned -o jsonpath='color={.data.color} count={.data.count}{"\n"}'
```

把你实际看到的两个值记下来。若 color 消失，先看是不是 alice 的记录也不在了，不要急着改文档结论。

然后制造冲突：

```bash
kubectl apply --server-side --field-manager=bob -f cm-b.yaml
kubectl get cm owned -o jsonpath='{.data.color}{"\n"}'
```

预期：Apply 失败，输出中包含 conflict、字段 `data.color` 和 manager `alice`。随后执行 get 仍应得到 blue，count 保持上一步的值。冲突会导致整个请求被拒绝，而不是只丢弃冲突字段、继续写入其他内容。如果实际错误文本不同，应以集群输出为准。

然后强制：

```bash
kubectl apply --server-side --field-manager=bob --force-conflicts -f cm-b.yaml
kubectl get cm owned -o jsonpath='{.data.color}{"\n"}'
kubectl get cm owned -o jsonpath='{range .metadata.managedFields[*]}{.manager}={.operation}{"\n"}{end}'
```

预期：值变成 red。`managedFields` 里能看到 bob。再让 alice 不带 force 地 apply `cm-a.yaml`，这次应是 alice 被拒绝。所有权在 bob 手上。

### 实验 2：client-side 的注解

换一个对象名称，避免与实验 1 的 manager 混在一起。

```bash
kubectl create configmap plain --from-literal=k=v --dry-run=client -o yaml | kubectl apply -f -
kubectl get cm plain -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}{"\n"}'
```

预期：注解里是一份 JSON，包含这次 apply 的配置。再用 server-side 写一个新对象：

```bash
kubectl apply --server-side --field-manager=ssa -f cm-a.yaml
kubectl get cm owned -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}{"\n"}'
```

如果实验 1 已经通过 Server-Side Apply 创建了 `owned`，这条注解应为空，因为只有 client-side apply 会写入它。不要在同一个对象上先执行 client-side、再执行 Server-Side Apply 来做对照，否则旧注解可能仍然存在，影响结论。

### 实验 3：大对象，需验证

选择一份字段很多的 CRD，或者在实验 CRD 的 schema 中加入无实际意义的 `description`，把 YAML 扩充到明显超过几百 KB。先执行：

```bash
kubectl apply -f huge-crd.yaml
```

若失败，保存完整错误。对照是不是注解长度。然后：

```bash
kubectl apply --server-side --field-manager=crd-install --force-conflicts -f huge-crd.yaml
```

`--force-conflicts` 只在确实和已有 manager 冲突时需要。第一次创建通常不用。把两次的成功或失败原文都留下。本篇不预测你这份 CRD 的字节数一定越过 262144，那取决于你撑了多大。

### 清理

```bash
kubectl delete cm owned plain --ignore-not-found
```

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 两个流水线互相覆盖，从不冲突 | 都没加 `--server-side`，或 `--field-manager` 用了同一个名字 | 各用一个稳定的 manager 名字，并打开 server-side |
| 每次 Apply 都要 `--force-conflicts` 才成功 | 另一个活着的流程拥有这些字段 | 先看 `managedFields` 是谁。不要把 force 写进默认参数 |
| client-side apply 报注解太长 | last-applied 要把整份配置再存进 annotations | 改用 server-side。确认错误原文后再下结论 |
| 手工删了 managedFields，冲突还在 | 该字段由 API Server 维护，下一次请求仍按服务端记录判断 | 不要 patch 这个字段。用正确的 manager 或一次明确的 force |
| apply 和 replace 交替之后，删除键不生效 | replace 不保留 last-applied 注解 | 不要混用。文档写明这种混用不受支持 |

## 自测题

1. field manager 为什么不能每条 CI 任务换一个随机名字？
2. 冲突被拒绝时，字段的值是请求里的新值还是原来的值？
3. `last-applied-configuration` 和 `managedFields` 各回答什么问题？
4. 什么情况下 `--force-conflicts` 是在转移问题而不是解决问题？

<details markdown="1"><summary>答案</summary>

1. manager 标识的是一条持续的工作流。名字一变，API Server 就把它当成新的写入者，它会和自己上一次的写入冲突，或者失去对旧字段的所有权。
2. 原来的值。冲突的 Apply 不会部分写入那些字段。
3. 注解保存的是 kubectl 上次 apply 的整份配置，用来做 client-side 的三方合并。managedFields 记录每个字段归哪个 manager，用来在 Server-Side Apply 时发现冲突。
4. 对方控制器或流水线仍会继续写同一字段。你夺走所有权之后，下一次轮到对方被拒绝，值仍会争用。需要先决定谁才是这个字段的唯一写入者。

</details>

## 延伸阅读与参考资料

- [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)：field manager、冲突、`--force-conflicts`、`managedFields`，以及和 last-applied 注解的差别。
- [Declarative Management of Kubernetes Objects Using Configuration Files](https://kubernetes.io/docs/tutorials/object-management-kubectl/declarative-object-management-configuration/)：`kubectl.kubernetes.io/last-applied-configuration` 的写入方式，以及不要把 apply 和 create/replace 混用。

## 下一篇预告

下一篇给控制器发一张短期令牌，并用 Role 和 ValidatingAdmissionPolicy 把“能写哪些字段”从约定变成集群会拒绝的规则。
