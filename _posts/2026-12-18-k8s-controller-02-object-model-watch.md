---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第2篇：API Server 的对象模型与 list/watch"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "watch"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 2
description: "拆开一个对象的 metadata，分清 uid、resourceVersion 和 generation，并看清控制器如何用 list 加 watch 观察变化。"
---

## 学习目标

- 能在一份对象 JSON 里指出 `spec`、`status`、`metadata.uid`、`metadata.resourceVersion`、`metadata.generation` 各自回答的问题。
- 能解释为什么客户端必须将 `resourceVersion` 当作不透明字符串，除了比较新旧之外不能做其他解析，也不能自行构造。
- 能描述 list 然后 watch 的顺序，以及 HTTP 410 之后客户端应该做什么。
- 能用 `kubectl get --raw` 和 `kubectl -v=8` 看到一次真实的 GET / watch，而不是只看表格输出。

## 前置知识

上一篇区分了期望状态与实际状态，并通过 ReplicaSet 说明控制器如何根据当前状态进行 reconcile。这一篇继续回答它“如何发现变化”：对象是什么形状的，API Server 又如何把变化通知给控制器。

版本仍以 Kubernetes 1.36、1.37 和写作时的 1.38.0 为范围。Pod 的 `metadata.generation` 有一段专门的历史，下面会单独写，不要把它和 Deployment 的 generation 混成同一句话。

## 引子

`kubectl get deploy nginx` 只显示一张整理后的表格。控制器看到的并不是这张表，而是 API Server 中的对象，以及一条可能中断的 watch 数据流。

排障时，最容易混淆的是 `uid`、`resourceVersion` 和 `generation`。它们都可能变化，外观看起来也像计数器，但只有一个表示“期望状态已经更新到下一版”。如果把含义弄反，可能把一次 status 刷新误判成用户修改了副本数，甚至在缓存过期后仍相信本地列表。

## 正文

### 一份对象里实际有什么

打开一个 Deployment，可以看到顶层包含 `apiVersion`、`kind`、`metadata`、`spec` 和 `status`。其中，`spec` 是你声明的期望状态，`status` 是系统记录的当前状态，这一点上一篇已经根据官方对象文档说明过。

`metadata` 并不是“若干标签”的泛称。与控制器判断密切相关的至少有三个字段，它们的定义都能在 [ObjectMeta](https://kubernetes.io/docs/reference/kubernetes-api/definitions/object-meta-v1-meta/) 中找到：

| 字段 | 官方定义在回答什么 | 谁可以改 |
|---|---|---|
| `uid` | 时间和空间上唯一的值。一般在创建成功时由服务端生成，PUT 时不允许改 | 系统，只读 |
| `resourceVersion` | 表示这个对象内部版本的不透明值。客户端用它发现对象变了，也用它做乐观并发、以及 watch | 系统，只读。必须原样送回服务端 |
| `generation` | 表示期望状态某一版的序号 | 系统，只读 |

这三个字段的变化时机不同。

- 只要对象的持久化内容发生变化，`resourceVersion` 就会更新。它表示 etcd 中这条记录的版本，而不是“用户意图的第几个版本”。官方 API 概念文档指出，每个对象都有 `resourceVersion`，用于表示资源在底层存储中的版本；对于同一资源类型，这些字符串可以作为单调递增的整数排序，但客户端仍应把它们视为不透明值。
- `uid` 在对象的整个生命周期内保持不变。对象被删除后再重建，新对象会获得新的 `uid`。如果控制器只按名称缓存而不检查 `uid`，就可能把先后出现的两个同名对象当成同一个对象。
- `generation` 跟踪的是期望，不是每一次 status 心跳。

在自定义资源中，这条规则写在 CRD 文档的 Subresources 一节：除 `.metadata` 或 `.status` 外，其他修改都会让 `.metadata.generation` 增加。也就是说，修改 spec 会增加 generation；只修改 status、标签或注解等 metadata 不会增加。内置 Deployment 在实验中也表现出相同规律。本文通过实验确认这一点，不把 CRD 文档中的描述直接当作所有内置类型的源码行为。

Pod 曾是一个例外，这一点后来已经补齐。KEP-5067 在 1.35 版本标为 stable。按 KEP 的实现，新建 Pod 时 API Server 将 `metadata.generation` 设为 1，每次更新 PodSpec 时再加 1。在此之前，Pod 的 generation 不会随 spec 更新而变化，控制器无法仅凭这个字段判断 kubelet 是否已处理最新的 Pod spec。1.36 到 1.38 都晚于 1.35，因此这个版本范围内的 kind 集群应支持 Pod generation。如果节点镜像更旧，请先运行 `kubectl version`，不要想当然地认为 Pod 与 Deployment 的行为完全相同。

### status 是另一条 URL

许多资源将 status 实现为 subresource（子资源）。CRD 文档对自定义资源的说明很直接：

- 向 `/status` 发送 PUT 时，服务端只处理 status；对象其他部分的修改会被忽略。
- 向资源本身发送 PUT、POST 或 PATCH 时，服务端会忽略对 status 的修改。

因此，“我 patch 了整个对象，为什么 status 没有更新”通常并非权限问题，而是请求地址不对。读取 status 仍通过对象本身的 GET；更新 status 则要访问子资源。第 4 篇会用 `kubectl patch --subresource=status` 模拟控制器操作。这里先记住：子资源仍属于同一个对象，只是暴露在另一条端点上。

### list，然后从那个 resourceVersion 开始 watch

官方文档把 watch 定义为用于追踪变化的数据流，可以高效地发现资源变更。客户端先通过 list（或 get）取得当前集合及 `resourceVersion`，再使用这个版本发起 watch。随后返回的是该版本**之后**发生的 create、delete 和 update，避免客户端在“读取当前状态”和“开始订阅”之间遗漏事件。

连接断开后，客户端可以从最后收到的 `resourceVersion` 重新 watch，或者重新 list 后再开始订阅。client-go 中负责这项工作的是 `k8s.io/client-go/tools/cache` 包里的 Reflector。v0.38.0 的 `ListAndWatchWithContext` 注释也明确了顺序：先列出全部对象，取得调用当时的 resourceVersion，再基于它发起 watch。

```mermaid
sequenceDiagram
  participant C as 控制器 / Reflector
  participant A as API Server
  C->>A: LIST
  A-->>C: 对象列表 + resourceVersion
  C->>A: WATCH ?resourceVersion=那个值
  A-->>C: ADDED / MODIFIED / DELETED / BOOKMARK
  Note over C,A: 连接断开
  C->>A: 用最后的 resourceVersion 再 WATCH
  A-->>C: 410 Gone（版本已被压缩掉）
  C->>A: 清空本地缓存，重新 LIST
```

图中的最后一步不是“重试同一个 watch”。旧版本已经失效，只能重新 list。

### 410 Gone 不是网络故障

API Server 不会无限期保留所有旧的 resourceVersion。如果客户端请求的版本早于服务端仍保存的最早版本，服务端可能返回 HTTP 410 Gone。客户端必须识别 410、清空本地缓存，重新执行 get 或 list，再用新返回的 resourceVersion 建立 watch。

client-go v0.38.0 的 `isExpiredError` 把 `ResourceExpired` 和 `Gone` 都当成这种情况。注释里还写了历史包袱：1.17 及更早对 410 的 Reason 不统一，1.18 之后服务端固定用 Expired。你在 1.36 以上的集群上看到的是 Expired 这一支，但客户端仍然兼容 Gone。

刚创建的 kind 集群历史较短，使用很小的 resourceVersion 发起 watch **不一定**会得到 410，因为这个版本可能仍然存在。因此本文不把 410 作为必现实验。要观察它，需要集群已经发生过 compaction；判断依据应是响应码，而不是某段固定的错误文本。

list 请求也可能返回 410。带 `limit` 的 list 会返回 continue token，其中编码了 resourceVersion 和续读位置。如果 token 中的 resourceVersion 已不可用，服务端同样返回 410。官方说明指出：若客户端需要一份一致的列表，就必须丢弃 continue 并从头 list；也可以使用 410 响应中的新 token 继续读取，但随后得到的列表已经不再与第一页处于同一个快照。

### informer 在 watch 之上又做了什么

Reflector 负责完成“列出对象和持续接收变化”。控制器通常不直接逐行解析 watch，而是通过 informer 使用一份按 key 索引的本地缓存；watch 事件负责更新缓存，业务代码从缓存读取对象，并通过工作队列触发 reconcile。

这会带来两个与排障直接相关的结果。

1. 控制器“此刻看到的状态”可能略微落后于 API Server；在缓存追上之前，reconcile 使用的仍是旧对象。
2. 410 如果没被正确处理，缓存会停在过期快照上，控制器仍根据这份快照做事。表现不是连接报错，而是决策过时。

第 1 篇提到控制器应根据当前状态进行幂等操作。这一篇补充了前提：这里的“当前状态”必须来自一次成功的重新 list，而不能来自已经返回 410、无法再继续使用的 watch。

## 动手实验

沿用上一篇的 kind 集群即可。没有的话：

```bash
kind create cluster --name controller-demo
kubectl create deployment nginx --image=nginx:1.27 --replicas=2
kubectl rollout status deployment/nginx
```

### 实验 1：把三个字段读出来

```bash
kubectl get deploy nginx -o jsonpath='uid={.metadata.uid}{"\n"}rv={.metadata.resourceVersion}{"\n"}gen={.metadata.generation}{"\n"}'
```

记下这三个值。然后只改一个注解，再改副本数。

```bash
kubectl annotate deploy nginx demo=$(date +%s) --overwrite
kubectl get deploy nginx -o jsonpath='after-annotation rv={.metadata.resourceVersion} gen={.metadata.generation}{"\n"}'
kubectl scale deploy nginx --replicas=3
kubectl get deploy nginx -o jsonpath='after-scale rv={.metadata.resourceVersion} gen={.metadata.generation}{"\n"}'
```

预期：

- 两次之后 `uid` 不变。
- 两次之后 `resourceVersion` 都变，而且按整数解释时是增大的。不要依赖它的位数或前缀。
- 只改注解时 `generation` 不变；`scale` 改的是 spec，`generation` 增加 1。

如果第二次 generation 没变，先确认 scale 真的改了 spec：`kubectl get deploy nginx -o jsonpath='{.spec.replicas}'` 应是 3。

### 实验 2：用 -v=8 看请求

```bash
kubectl get deploy nginx -v=8
```

在输出里找一行包含 `GET` 和 `/apis/apps/v1/namespaces/default/deployments/nginx` 的请求。这就是 kubectl 实际打到 API Server 的调用。表格是客户端渲染的，不是 API 的返回形态。

再看原始 JSON：

```bash
kubectl get --raw /apis/apps/v1/namespaces/default/deployments/nginx | head -c 400
echo
```

预期：响应以 `{"kind":"Deployment"` 开头，里面能看到 `metadata`、`spec`、`status`。

status 子资源是另一条路径：

```bash
kubectl get --raw /apis/apps/v1/namespaces/default/deployments/nginx/status | head -c 200
echo
```

预期：仍然是一个 Deployment JSON。差别在端点。向这条路径写入时，服务端只接受 status 的变更。写入实验放到第 4 篇，避免在还没讲 conditions 时把 status 写坏。

### 实验 3：看一条 watch

先取当前 resourceVersion，再打开一条最多 20 秒的 watch。另开终端把副本数改回 2。

```bash
RV=$(kubectl get deploy nginx -o jsonpath='{.metadata.resourceVersion}')
kubectl get --raw "/apis/apps/v1/namespaces/default/deployments?watch=1&fieldSelector=metadata.name=nginx&resourceVersion=${RV}&timeoutSeconds=20"
```

另一个终端：

```bash
kubectl scale deploy nginx --replicas=2
```

预期：watch 那一侧打出一行 JSON，`"type":"MODIFIED"`，对象里的 `spec.replicas` 为 2，`metadata.resourceVersion` 比你传入的更大。20 秒内没有修改的话，命令因 `timeoutSeconds` 结束，退出码不一定是 0，这不表示集群故障。

不要把 `resourceVersion=0` 或空版本的语义背下来当成“从开头回放”。你要的是“从这个已知版本之后的变更”，所以用刚刚 GET 到的值。

### 清理

如果这个集群只为本系列实验而建：

```bash
kind delete cluster --name controller-demo
```

后面几篇还会用 kind。可以留着，在第 8 篇结束时再删。

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 改了注解，generation 也增加了 | 这次补丁同时改了 spec，或者你看的是 resourceVersion | 用 jsonpath 分开打印两个字段，并 `kubectl diff` 确认补丁内容 |
| Pod 的 generation 一直不变，Deployment 却会变 | 节点版本早于 Pod generation 稳定的 1.35 | `kubectl version`。1.36 及以上不应再出现这个问题 |
| 控制器日志里出现 410 或 ResourceExpired 后行为停滞 | watch 的 resourceVersion 已被压缩掉，本地缓存没丢 | 正确实现会重新 list。自己写的客户端若没有这条路径，缓存就是错的 |
| `kubectl get --raw` 的 watch 一直没输出 | 另一个终端还没产生变更，或 fieldSelector 写错 | 先确认 `RV` 是刚取的；再做一次 scale |
| 把 resourceVersion 当成从 1 开始的计数器写进逻辑 | 它是不透明字符串，只保证同一资源类型上可按整数比较新旧 | 只保存服务端给的值，并原样传回去 |

## 自测题

1. 只更新 status 时，`resourceVersion` 和 `generation` 哪个应该变？依据是什么？
2. watch 断开但没有 410，客户端最小的正确动作是什么？
3. 收到 410 之后为什么不能带着旧 resourceVersion 再 watch 一次就结束？
4. `uid` 相同、`resourceVersion` 不同，说明这是同一个对象的两次写入，还是同名的两个对象？

<details markdown="1"><summary>答案</summary>

1. `resourceVersion` 会变，因为它标记存储中的对象版本，status 写入也是一次持久化更新。`generation` 表示期望状态的序号；CRD 文档写明对 `.status` 的修改不增加 generation。Deployment 上用本篇实验 1 的对照来核对。
2. 从最后收到的 resourceVersion 重新 watch，或者重新 list 再 watch。两条都是官方文档允许的。
3. 410 表示服务端已经不提供那个历史版本。再请求同一次版本还会失败。必须重新 list，用新的 resourceVersion 建立 watch，并清掉基于旧版本建立的本地缓存。
4. 同一个对象。`uid` 在对象存续期间不变；删除后重建会得到新的 uid。`resourceVersion` 不同只说明这个对象又被写过。

</details>

## 延伸阅读与参考资料

- [ObjectMeta](https://kubernetes.io/docs/reference/kubernetes-api/definitions/object-meta-v1-meta/)：`uid`、`resourceVersion`、`generation` 的字段定义。
- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)：resourceVersion、watch，以及 410 Gone 时必须重新 list。
- [CustomResourceDefinition](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)：generation 在自定义资源上何时增加；status 子资源忽略 spec，主资源写入忽略 status。
- [KEP-5067 Pod Generation](https://www.kubernetes.dev/resources/keps/5067/)：Pod 的 generation 从 1.33 alpha 到 1.35 stable。
- [client-go `ListAndWatchWithContext`](https://github.com/kubernetes/client-go/blob/v0.38.0/tools/cache/reflector.go)：v0.38.0，先 list 再按当时的 resourceVersion watch；`isExpiredError` 识别 410。

## 下一篇预告

下一篇自己写一份带 schema 的 CRD，看 API Server 在 CRD 尚未 Established 时为什么会拒绝自定义对象。
