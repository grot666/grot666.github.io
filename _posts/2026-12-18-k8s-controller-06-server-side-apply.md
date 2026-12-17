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

第 4 篇要求人改 spec、控制器改 status，而且不要用整对象覆盖。那条纪律在多个客户端同时写 spec 时不够用：两个人都有权改 `spec.replicas`，后一次写入会盖住前一次，Git 和控制器都觉得自己是对的。这一篇讲 API Server 如何记住“这个字段上次是谁的”。

## 引子

流水线用 `kubectl apply` 维护一份 ConfigMap。平台控制器也在改同一个键。第二天键的值在两个内容之间跳，Git 里的提交却没有对应改动。`kubectl get -o yaml` 能看见 `metadata.managedFields`，里面有两个 manager。没有这段信息时，你只能怪“集群不稳定”。

Server-Side Apply 把这种跳变变成一次被拒绝的请求。冲突是一种状态错误：Apply 试图修改另一个 manager 也声称在管理的字段。请求失败，字段保持原样，直到有人用 `--force-conflicts` 明确夺走所有权，或者改去写一个对方没声明的字段。

## 正文

### manager 是流程，不是账号

文档把 manager 定义成修改对象的一条不同的工作流。Server-Side Apply 必须带 `fieldManager` 查询参数。不是 Apply 的普通更新，则可能从 User-Agent 推断。kubectl 里这个名字来自 `--field-manager`。不写的话，kubectl 会用自己的默认名字。两个流水线若都用默认名字，API Server 会把它们当成同一个 manager，冲突检测就废了。

名字应该区分流程：`gitops-prod`、`scale-controller`，而不是区分某一次请求。同一条流水线反复 Apply，manager 名字保持不变，它才能在自己拥有的字段上继续改，而不会和自己冲突。

管理信息存在对象的 `.metadata.managedFields`。文档的提醒是：这个字段由 API Server 维护，应当避免手工更新。用普通 update 或不用 Server-Side Apply 的 patch 确实可能改到它，但文档把这种做法标成强烈不建议，只在记录已经不一致时才值得考虑，而正常操作下不该出现那种不一致。你把它写进 Git，下一次 Apply 仍按服务端记录判断冲突。

一条管理记录里要看的不只是名字。文档给出的结构包括 `manager`、`operation`、`apiVersion`、`fieldsType: FieldsV1`，以及 `fieldsV1` 里的字段集合。`operation` 只有两种：最后一次改这些字段的请求若是 Server-Side Apply patch，则为 `Apply`；否则是 `Update`。`kubectl edit`、`kubectl patch` 这类普通写入会落成 `Update`，manager 往往从 User-Agent 推断，而不是你在 `--field-manager` 里起的名字。排障时先分开这两种 operation，再决定该找哪条流水线。

### 冲突只发生在双方都声称拥有、且值不同的字段

文档的判定很具体：值不同、并且属于另一个 manager 的字段，才会冲突。两个 Apply 把同一个字段写成同一个值，他们共享这个字段的所有权。之后任何一方再改这个共享字段，都会冲突。所以“两个客户端都在更新对象”不等于冲突。一个只写 `data.color`，一个只写 `data.count`，可以共存。两边都写 `data.color: blue`，也可以共存，直到有人把 blue 改成别的。

共享所有权解释了“昨天不报错、今天突然 409”的情况。两边清单曾经一致，Git 只改了一边，另一边仍是旧值，下一次 Apply 才爆。实验里 alice 写 blue、bob 写 red，值不同，所以第二条在不带 force 时失败。

kubectl 在冲突时用 `--force-conflicts`，对应 API 的 `force=true`。文档的说法是：若覆盖是有意的（或 Apply 的一方是控制器这类自动化流程），把 force 打开再请求一次，于是你成为该字段的唯一 manager。它不是默认，也不该写进每条给人用的流水线。强制之后，对方的下一次 Apply 会反过来和你冲突。所有权转移了，争用还在。

第 4 篇的 generation 仍按 spec 变化。冲突被拒绝时，spec 没变，generation 也不该变。不要把 HTTP 409 理解成“写了一半”。

文档对控制器另有一句，和对人的流水线相反：控制器应当对自己拥有并管理的对象始终 force conflicts，因为它们通常无法停下来等人处理冲突。人提交的 Git 应当在冲突时失败，让人去看 `managedFields`。控制器如果在自己负责的 status 上被挡住又不告警，条件会停在旧的 observedGeneration。

### 清单里拿掉的字段，只有没人共有时才删

后续 Apply 不再包含某个字段时，Server-Side Apply 会看还有没有别的 manager 拥有它。没有别人，字段从线上对象删掉，若有默认值则回到默认值。有别人，你这次只是放弃自己的所有权，值留在对方手里。所以“我从 YAML 里删了键，线上一定消失”只在你是唯一所有者时成立。

这和 client-side apply 不是同一条路径。client-side 问的是“上次文件里有、这次没有”。server-side 问的是“还有没有别的 manager 声明这个字段”。

### 有的结构只能整块交接

文档区分 atomic 和 granular。granular 的 map 允许不同 manager 各改各的键。atomic 表示整个 map 只能由一个 manager 整块替换。列表也一样：标成 atomic 时合并是整表替换，同一时刻一个 manager 拥有整张表；标成 set 或 map 时，不同 manager 可以各管条目。实验 1 若能让 color 和 count 分属两人，说明这份 ConfigMap 的 `data` 在你这个版本上是按键划分的。不要把同一次观察套到 conditions 或其他类型上。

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

### 注解有上限，大 CRD 会先死在 client-side apply

last-applied 注解是 `metadata.annotations` 的一项。注解整体过大时，API Server 会拒绝对象。公开讨论里常见的校验句是 `metadata.annotations: Too long: must have at most 262144 bytes`。这不是 Server-Side Apply 文档里的句子。本篇不把它写成规范原文。实验给出制造方法：对一份很大的 CRD 做 **不带** `--server-side` 的 apply。若失败信息提到 annotations 太长，和 262144 这个上限对照；若文本不同，把你集群的原文记下来，不要改成本篇的句子。

同一份 CRD 改用 `kubectl apply --server-side --field-manager=crd-install` 再试。Server-Side Apply 不依赖那条会膨胀的注解，很多“client-side apply 写不进去的 CRD”因此可以写进去。若 server-side 也失败，原因就不是这条注解，去看 schema 和 NonStructural，那是第 3 篇的问题。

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

左边死在对象大小，右边死在所有权。两种失败不要用同一个“apply 不行”概括。

## 动手实验

```bash
kind create cluster --name controller-demo 2>/dev/null || true
```

准备两份只有一个键不同的 ConfigMap。存成 `cm-a.yaml` 和 `cm-b.yaml`。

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

预期：apply 失败，输出里能看到 conflict，以及字段 `data.color` 和 manager `alice`。随后的 get 仍应读到 blue。count 保持上一步的值。冲突会拒绝整次请求，不是只丢掉冲突键、其余照写。若你看到的错误文本和这里不同，以集群输出为准。

然后强制：

```bash
kubectl apply --server-side --field-manager=bob --force-conflicts -f cm-b.yaml
kubectl get cm owned -o jsonpath='{.data.color}{"\n"}'
kubectl get cm owned -o jsonpath='{range .metadata.managedFields[*]}{.manager}={.operation}{"\n"}{end}'
```

预期：值变成 red。`managedFields` 里能看到 bob。再让 alice 不带 force 地 apply `cm-a.yaml`，这次应是 alice 被拒绝。所有权在 bob 手上。

### 实验 2：client-side 的注解

换一个名字，避免和实验 1 的 manager 搅在一起。

```bash
kubectl create configmap plain --from-literal=k=v --dry-run=client -o yaml | kubectl apply -f -
kubectl get cm plain -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}{"\n"}'
```

预期：注解里是一份 JSON，包含这次 apply 的配置。再用 server-side 写一个新对象：

```bash
kubectl apply --server-side --field-manager=ssa -f cm-a.yaml
kubectl get cm owned -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}{"\n"}'
```

若实验 1 已经用 server-side 创建了 `owned`，这条注解应该为空。client-side 才会写它。不要对同一个对象先 client-side 再 server-side 来做这个对照，否则旧注解可能还留着，结论会脏。

### 实验 3：大对象，需验证

选一份字段很多的 CRD，或把实验用的 CRD schema 用无意义的 `description` 撑大，使 YAML 明显超过几百 KB。先：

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
