---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第4篇：状态回写，generation、observedGeneration 与 conditions"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "conditions"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 4
description: "用 status 子资源扮演控制器，把 generation 和 condition 上的 observedGeneration 对齐，判断这一版 spec 有没有被处理过。"
---

## 学习目标

- 能说明 `.metadata.generation` 在自定义资源上什么时候加一，什么时候不加。
- 能读一条 condition，指出 `type`、`status`、`reason`、`lastTransitionTime`、`observedGeneration` 各自的含义。
- 能判断“Ready=True”是否过期：比较 condition 的 `observedGeneration` 和对象的 `metadata.generation`。
- 能用 `kubectl patch --subresource=status` 只写 status，并验证这次写入没有增加 generation。

## 前置知识

第 2 篇区分了 `resourceVersion` 和 `generation`。第 3 篇的 Widget CRD 打开了 status 子资源，并引用了 CRD 文档里的规则：除了 `.metadata` 和 `.status`，其他变更才会增加 `.metadata.generation`。这一篇用这个规则做判断，不再重复 CRD 怎么写。

Pod 的 generation 历史不同，见第 2 篇的 KEP-5067。下面的实验用自定义资源，不拿 Pod 当例子。

## 引子

Widget 的 `status.conditions` 里有一条 `Ready=True`。你刚把 `spec.color` 从 blue 改成 red，页面仍显示就绪。这条 condition 是上一版 spec 留下的。

只看 `status` 的布尔值，会把旧结论当成新结论。标准 condition 里有一个专门对付这件事的字段：`observedGeneration`。API 的定义是：它表示这条 condition 依据的那次 `.metadata.generation`。例如对象的 generation 已经是 12，而 condition 上仍是 9，这条 condition 相对当前对象就是过期的。

## 正文

### generation 只数期望

对第 3 篇那种带 schema 的自定义资源，generation 是期望状态的序号。改 `spec` 会加一。改标签、注解，或者只写 status，不加。`resourceVersion` 则每次持久化都变，不能拿来回答“用户的意图变了没有”。

控制器的完成条件因此是一个等式，而不是“我曾经成功过”：

```text
status 里记录的 observedGeneration == metadata.generation
并且对应的 condition.status 是 True
```

左边小于右边，说明 spec 又变了，上次的成功作废。左边等于右边且 status 为 False，说明控制器已经看过这一版，但结果是失败，不需要再假装自己还没处理。

### 一条 condition 里有什么

[Condition](https://kubernetes.io/docs/reference/kubernetes-api/definitions/condition-v1-meta/) 描述资源当前状态的一个方面。字段里这几个是必填的：

| 字段 | 含义 |
|---|---|
| `type` | CamelCase，或 `foo.example.com/CamelCase` |
| `status` | `True`、`False`、`Unknown` 三者之一 |
| `reason` | 给程序看的标识，CamelCase，不能是空字符串 |
| `lastTransitionTime` | 这次 status 从另一个值变过来的时间。若不知道底层变化时刻，可以用 API 字段发生变化的时间 |

`message` 给人读，可以为空。`observedGeneration` 可选，但是你自己的控制器应该写上。不写的话，调用方无法把这条 condition 绑定到某一版 spec。

Pod 的 condition 也有 `observedGeneration`，文档写的是：记录这条 condition 时 Pod 的 `.metadata.generation`。内置工作负载和自定义资源用的是同一套比较方法。

`lastTransitionTime` 只在 `status` 变化时更新。`reason` 或 `message` 变了、`status` 没变，不应该刷新这个时间。否则“最近一次状态翻转”就失去了意义。实验里我们让 status 从缺省变成 True，所以要写一个新的时间。

### status 不进 Git

status 是控制器的观察，不是人的期望。把它提交进 Git 会有两个直接后果。

1. 下一次 apply 若打在主资源上，CRD 的 status 子资源规则会忽略清单里的 status，Git 里的状态不会生效，仓库却充满无意义 diff。
2. 若有人关掉子资源或用替换整对象的客户端，Git 里的旧 Ready=True 会覆盖集群里更新的失败状态。

Widget 的清单只保留 `spec`。status 只出现在集群里，由控制器通过 `/status` 写入。

### 用子资源写入，避免把自己的观察算成新期望

`kubectl patch --subresource=status` 打到的是 `/status`。按 CRD 文档，这条路径忽略 status 以外的修改，因此不会增加 generation。若 generation 增加了，说明请求打到了主资源：要么 kubectl 太旧、不认识 `--subresource`，要么 CRD 没有打开 status 子资源。

控制器写 status 时要带上它处理的那一版 generation，而不是“写 status 之后再 GET 一次看到的 generation”。顺序是：读对象，记住 generation，做完工作，把这个数字写进 `observedGeneration`。中途 spec 又被修改的话，写回去的数字会小于新的 generation，调用方能看出这条 status 已经旧了。这是正确结果，不是写入失败。

### 用数字把“过期”说死

设 generation 目前是 2，condition 是 Ready=True，observedGeneration 也是 2。这表示控制器看过 color=red 这一版，并且认为可以就绪。

接着有人把 color 改成 green。API Server 把 generation 加成 3。status 里的 Ready=True 还在，但 observedGeneration 仍是 2。读状态的人要同时看两个数：

- 相等且 True：这一版期望已经被接受。
- 相等且 False：这一版已经被处理，结果是失败。继续用旧 spec 重试没有意义，要改 spec 或修控制器。
- 对象 generation 更大：status 描述的是旧版。可以当未知，不要当成功。
- status 为 Unknown：控制器还没得出 True 或 False。不要把缺省当成 False。

Unknown 是三态里的一等公民，不是空字符串。探针还没跑、依赖的缓存还没同步，都应该写 Unknown，而不是沿用上一次的 True。沿用上一次又不更新 observedGeneration，就会制造本节开头的假就绪。

### 控制器不要用整对象 PUT 回写

读到的对象里既有 spec 也有 status。新手控制器常把这份对象改完 status 再 PUT 回主资源。两条坏处叠在一起：主资源写入会忽略 status（白写），若实现上绕过子资源做了替换，又可能用读到的旧 spec 盖掉用户刚刚提交的新 spec。

只向 `/status` 提交 status。spec 一个字节都不要放进这次请求的意图里。kubectl 的 `--subresource=status` 就是这条路径。自己的控制器里对应的是 status 子资源的 Update 或 Patch，不是主资源的 Update。

Git 侧的清单同样不要带 status。否则每次渲染都会和集群里的观察打架，diff 里全是 Ready 和 lastTransitionTime。那些字段的生命周期是控制器的循环，不是 Git 提交。

### 和 resourceVersion 再比一次

一次成功的 status 写入仍然会改变 `resourceVersion`，因为存储里的对象变了。它不改变 generation。所以：

- 想知道“期望有没有新版本”，读 generation。
- 想知道“这条 condition 跟哪一版期望绑定”，读 observedGeneration。
- 想做乐观锁，把 GET 到的 resourceVersion 原样放进下一次写请求。写完它就作废，不能写进 Git，也不能拿来和 generation 比大小。

三个数答三个问题。排障记录里只贴一个数字，后面的人无法判断该重试、该改 spec，还是该等控制器。

Deployment 一类内置对象通常也在 `status.observedGeneration` 记录控制器处理过的 generation。scale 之后对比它和 `.metadata.generation`。追不上，说明这一版 spec 还没被处理完，或者控制器没在跑。字段是否存在以你集群上的 `kubectl explain deployment.status.observedGeneration` 为准，不要凭记忆断言每个资源都有同名字段。Widget 实验不依赖这个内置字段。

比较时不要把 condition 数组里“任意一条 observedGeneration 相等”当成整份 status 已更新。一条 Ready 追上了，另一条 `Progressing` 仍指向旧 generation，说明控制器只写了一半。读的人要按 type 逐条看，而不是取数组里的最大值凑一个结论。第 8 篇写控制器时，每一轮 reconcile 应更新它负责的全部 condition，让它们的 observedGeneration 一起前进。漏掉一条，调用方就会在两条结论之间摇摆。

还有一种假象来自缓存。控制器从 informer 读到的对象，generation 可能已经是集群上的新值，但 status 仍是上一轮自己写的。它若不再读一次 API Server，就用这份缓存计算“已经追上”，会把还没写出去的结论当成已写出去。实验里我们用 kubectl 直接打 API Server，没有这层缓存。自己写控制器时，以 PATCH 的响应或随后的 GET 为准，不要用发出请求之前的本地副本宣布成功。第 2 篇的 410 和缓存过期，在这里变成错误的 Ready。把“写 status 的响应码是 200”和“generation 已经对齐”分成两行记在实验笔记里，缺一不可。响应成功只说明 API Server 接受了这次写入，对齐要靠你再读一次对象。再读时如果 generation 又变了，就再写一轮，不要手工把旧 condition 改成相等，也不要为了让等式成立去回滚 spec。等式用来发现过期，不是用来涂改历史。

```mermaid
sequenceDiagram
  participant U as 人 / Git
  participant A as API Server
  participant C as 控制器
  U->>A: 修改 spec.color
  Note over A: generation 从 1 变为 2
  C->>A: GET Widget
  C->>A: PATCH /status observedGeneration=2 Ready=True
  Note over A: generation 仍是 2
  U->>A: 再次修改 spec
  Note over A: generation 变为 3
  Note over C: condition 上仍是 2，结论过期
```

## 动手实验

沿用第 3 篇的 CRD 和 `widget/demo`。若已删除，先把第 3 篇的 `widget-crd.yaml`（带 status 子资源、不带 preserve 也行）和一份 `spec.color: blue` 的 Widget 重新 apply，并等到 Established。

### 实验 1：改 spec，generation 加一

```bash
kubectl get widget demo -o jsonpath='gen={.metadata.generation}{"\n"}'
kubectl patch widget demo --type=merge -p '{"spec":{"color":"red"}}'
kubectl get widget demo -o jsonpath='gen={.metadata.generation} color={.spec.color}{"\n"}'
```

预期：generation 比刚才大 1，color 为 red。这是主资源写入。

### 实验 2：只写 status

把下面的时间换成当前 UTC 时间。`lastTransitionTime` 是必填的。

```bash
NOW=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
GEN=$(kubectl get widget demo -o jsonpath='{.metadata.generation}')
kubectl patch widget demo --subresource=status --type=merge -p "{
  \"status\": {
    \"ready\": true,
    \"observedGeneration\": ${GEN},
    \"conditions\": [
      {
        \"type\": \"Ready\",
        \"status\": \"True\",
        \"reason\": \"Colored\",
        \"message\": \"spec.color has been observed\",
        \"lastTransitionTime\": \"${NOW}\",
        \"observedGeneration\": ${GEN}
      }
    ]
  }
}"
kubectl get widget demo -o jsonpath='gen={.metadata.generation} observed={.status.observedGeneration} ready={.status.conditions[0].status} reason={.status.conditions[0].reason}{"\n"}'
```

预期：`gen` 与 patch 之前相同，并等于 `observed`。`ready` 为 True。若 CRD schema 里 status 只声明了 `ready`、没有 `observedGeneration` 和 `conditions`，这次 patch 会报未知字段被裁剪或校验失败。把第 3 篇 schema 的 `status.properties` 换成：

```yaml
            status:
              type: object
              properties:
                ready:
                  type: boolean
                observedGeneration:
                  type: integer
                conditions:
                  type: array
                  items:
                    type: object
                    required: ["type", "status"]
                    properties:
                      type:
                        type: string
                      status:
                        type: string
                      reason:
                        type: string
                      message:
                        type: string
                      lastTransitionTime:
                        type: string
                        format: date-time
                      observedGeneration:
                        type: integer
```

改完 CRD 后重新 wait Established，再做实验 2。schema 没声明的 status 字段会被裁掉，这是第 3 篇的 pruning，不是 patch 语法错误。

### 实验 3：再改 spec，看旧 condition 过期

```bash
kubectl patch widget demo --type=merge -p '{"spec":{"color":"green"}}'
kubectl get widget demo -o jsonpath='gen={.metadata.generation} condGen={.status.conditions[0].observedGeneration} status={.status.conditions[0].status}{"\n"}'
```

预期：`gen` 比 `condGen` 大 1，`status` 仍是 True。这时不能把 Ready 当成对 green 的结论。控制器的下一轮 reconcile 应该把 `observedGeneration` 写成新的 generation，再决定 True 还是 False。

### 清理

```bash
kubectl delete widget demo --ignore-not-found
kubectl delete crd widgets.demo.example.com --ignore-not-found
```

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 写了 status，generation 也加一 | 请求打到了主资源，或 CRD 没有 status 子资源 | 确认命令里有 `--subresource=status`，CRD 该版本有 `subresources.status` |
| condition 是 True，但 spec 明显没生效 | `observedGeneration` 小于 `metadata.generation`，结论属于旧版 | 以 generation 相等为准，不要只看 status 布尔值 |
| patch status 后字段消失 | schema 没声明这些 status 字段，被 pruning | 把字段补进 CRD 的 status schema |
| `lastTransitionTime` 被拒绝 | 缺字段，或时间格式不是 date-time | 用 UTC 的 `YYYY-MM-DDTHH:MM:SSZ` |
| 把 resourceVersion 写进 Git 做并发控制 | 它每次写入都变，不能当期望版本 | 期望版本看 generation；乐观锁才用 resourceVersion，且只活在一次请求里 |

## 自测题

1. condition 的 `observedGeneration` 是 4，对象的 `metadata.generation` 是 6。Ready=True 说明什么，不说明什么？
2. 为什么只更新 status 不应该增加 generation？
3. `lastTransitionTime` 在什么时候才应该改变？
4. status 写进 Git 会在带 status 子资源的 CRD 上实际更新集群吗？

<details markdown="1"><summary>答案</summary>

1. 它只说明控制器在 generation 4 时认为 Ready。generation 6 的 spec 还没有被这条 condition 覆盖，结论过期。
2. generation 表示期望状态的序号。CRD 文档规定对 `.status` 的修改不增加它。status 是观察，不是新的期望。
3. 当 `status` 从 True、False、Unknown 中的一个变成另一个的时候。只改 reason 或 message 时不应更新它。
4. 不会。对主资源的 apply 或 patch 会忽略 status。Git 里的 status 只制造 diff，不会成为集群状态，除非客户端绕过子资源去替换整份对象。

</details>

## 延伸阅读与参考资料

- [Condition](https://kubernetes.io/docs/reference/kubernetes-api/definitions/condition-v1-meta/)：`observedGeneration` 落后于 `.metadata.generation` 时，condition 相对当前对象过期。
- [Pod Conditions](https://kubernetes.io/docs/concepts/workloads/pods/pod-condition/)：Pod condition 上的 `observedGeneration` 记录的是写入该条件时的 Pod generation。
- [CustomResourceDefinition](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)：status 子资源与 generation 的增减规则。

## 下一篇预告

下一篇看删除：对象先被打上 `deletionTimestamp`，finalizer 没清空之前它不会消失，ownerReference 决定子对象是跟着删还是变成孤儿。
