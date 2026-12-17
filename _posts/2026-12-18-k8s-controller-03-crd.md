---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第3篇：CRD，自定义 API 的定义方式"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "CRD"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 3
description: "写一份带 structural schema 和 status 子资源的 CRD，并看懂为什么 CRD 刚提交时自定义对象会被拒绝。"
---

## 学习目标

- 能读一份 CRD，指出 group、names、scope、served/storage version 和 OpenAPI schema 各管什么。
- 能说明 structural schema 至少要求哪些节点写出 `type`，以及 `x-kubernetes-preserve-unknown-fields` 关掉的是哪一段裁剪。
- 能解释 CRD 的 `Established` 条件和“立刻 apply 自定义对象失败”之间的关系。
- 能在 kind 里创建 CRD，用 `kubectl wait --for=condition=Established` 等到端点就绪，再提交 CR。

## 前置知识

上一篇看过内置 Deployment 的对象形状，以及 status 子资源是另一条 URL。这一篇用同一套对象模型登记一个你自己的资源类型。还没有控制器。控制器要到第 8 篇才写。这里只让 API Server 接受并校验这种对象。

## 引子

GitOps 仓库里多了一个 `kind: Widget`。流水线在 CRD 和 CR 同一次 apply 里提交，CR 报 `the server could not find the requested resource`。过几秒重试又成功了。

这不是 CR 的 schema 写错。CRD 对象先被存下来，服务这个 group/version 的 HTTP 端点要等 CRD 进入 `Established` 之后才出现。官方文档写的是：端点创建可能要几秒；`Established` 变为 True 且处理代码观察到之后，端点才开始服务。可靠的判断方法是观察 API Server 的 discovery 里是否已经出现这个资源。

## 正文

### CRD 登记的是资源，不是控制器

CustomResourceDefinition 本身是集群级对象，没有命名空间。它声明的自定义对象可以是命名空间级，也可以是集群级，由 `spec.scope` 决定：`Namespaced` 或 `Cluster`。删除命名空间时，其中的命名空间级自定义对象一并删除。这和内置对象一样。

一份最小 CRD 要回答四件事：

| 字段 | 作用 |
|---|---|
| `spec.group` 与 `metadata.name` | 组名。CRD 的名字必须是 `<plural>.<group>` |
| `spec.names` | plural、singular、kind。kind 是对象里的 `kind` |
| `spec.scope` | 自定义对象是 Namespaced 还是 Cluster |
| `spec.versions[]` | 这个组下提供哪些版本。`served: true` 的版本可以被请求；恰好一个 `storage: true` 的版本是写入 etcd 的编码 |

本篇只用一个 `v1`，同时 `served` 和 `storage`。多版本时，对象按当时的 storage version 落盘；storage version 改变后，旧对象不会被自动转换，只有新建或更新才写成新的 storage version。读的时候按 URL 里的版本要数据，API Server 在需要时做转换。转换策略（`None` 或 Webhook）是版本化文档的主题。没有第二个版本时，不要空写一个 webhook conversion。

### structural schema：没有 type 的字段不算数

CRD 使用 OpenAPI v3 校验 schema。Kubernetes 还要求它是 structural schema。文档的要求可以收成三条日常用得上的：

1. 根、object 的每个声明过的字段、array 的元素，都要有非空的 `type`。例外是标了 `x-kubernetes-int-or-string: true` 或 `x-kubernetes-preserve-unknown-fields: true` 的节点。
2. 出现在 `allOf` / `anyOf` / `oneOf` / `not` 里的字段，在这些逻辑组合之外也要声明一次。
3. 若 schema 里写了 `metadata`，只允许限制 `metadata.name` 和 `metadata.generateName`。

违反这些规则会记在 CRD 的 `NonStructural` condition 上，而不是在你提交 CR 时才含糊地失败。所以 CRD apply 成功只说明 CRD 对象被接受了，还要再看 conditions。

默认情况下，schema 里没声明的字段会被裁掉（pruning），所有版本都如此。想在某棵子树上保留未知字段，把 `x-kubernetes-preserve-unknown-fields: true` 标在那个节点上。文档里的例子是一个 `json` 字段：标了之后它可以存任意 JSON。如果同时写了 `type: object` 和部分 `properties`，声明过的子树恢复裁剪，没声明的兄弟字段仍保留。

这不是“把校验关掉”。标了 preserve 的节点仍受你写明的 `type` 约束。它只决定未声明的键会不会被 API Server 扔掉。控制器如果依赖一个没写进 schema 的字段，这个字段会在写入时消失，reconcile 永远看不到它。

### status 子资源把两条写入分开

在版本上声明 `subresources.status: {}` 之后，自定义资源就有了上一篇说过的那两条 URL。CRD 文档的原意是：

- 对 `/status` 的 PUT 只采纳 status，其余改动忽略，也只校验 status。
- 对资源本身的 PUT / POST / PATCH 忽略对 status 的改动。

于是人可以改 `spec`，控制器可以改 `status`，两边不会互相覆盖整份对象。没有这个子资源时，任何一次完整更新都可能把对方刚写的 status 用旧副本盖掉。第 4 篇的 `observedGeneration` 依赖于“status 写入不增加 generation”。generation 的规则也写在同一节：除了 `.metadata` 和 `.status`，其他变更都会让 `.metadata.generation` 加一。

### Established 是端点，不是 etcd 里有这份 CRD

CRD 写入成功和 REST 路径可调用是两件事。文档把顺序说成：可能要几秒；`Established` 为 True 并且被处理代码观察到之后，端点才开始服务。因此“创建 CRD 后立刻 apply CR”是一个应当失败的实验，不是脚本写得不够快。

`kubectl wait --for=condition=Established` 等的就是这个 condition。等 discovery 里出现该资源是文档认为可靠的办法；`kubectl wait` 是在等 CRD 对象上的 condition，和 discovery 缓存刷新仍可能有极短的间隙。实验里如果 wait 已经成功、第一次 apply CR 仍报 not found，再立即重试一次。若持续失败，看的是 CRD 的其他 condition，而不是再等同一个 Established。

```mermaid
flowchart LR
  A[apply CRD] --> B[etcd 中有 CRD 对象]
  B --> C{Established?}
  C -->|否| D[apply CR：资源不存在]
  C -->|是| E[discovery 出现端点]
  E --> F[apply CR：按 schema 校验并裁剪]
```

图里失败发生在端点出现之前。schema 校验发生在端点出现之后。两种错误信息不要混在一份排障记录里。

### 多版本只改 apiVersion，不会把旧对象重写一遍

只有一个版本时，上面的 CRD 就够了。一旦 `spec.versions` 里有两个 served 版本，就要面对存储和转换。

版本化文档写明：对象写入时，按当时的 storage version 存进 etcd。之后如果把 storage version 换成另一个版本，已经存着的对象不会被自动转换。只有新建或再次更新的对象，才会写成新的 storage version。一个对象在任意时刻只以一个 storage version 编码。从未当过 storage version 的版本里，不会有对象。

转换策略有两类。`None` 假定各版本 schema 相同，只把自定义对象的 `apiVersion` 改成被请求的那个版本，并可能按 schema 裁剪未知字段。schema 真的不一样时要用 Webhook，由外部服务做转换。没有 webhook 却把策略写成 Webhook，读旧对象会失败。本系列第 8 篇只用一个版本，避免在还没写控制器时引入转换服务。

判断端点是否就绪，除了看 `Established`，还可以问 discovery：

```bash
kubectl api-resources --api-group=demo.example.com
```

CRD 刚 apply、这条命令还没有 `widgets` 时，不要把 CR 的失败归到 schema。等 `api-resources` 能列出它，再谈校验和裁剪。

### 为什么 schema 必须结构完整

structural 规则看起来像校验器的洁癖，后面会变成 Server-Side Apply 的前提。字段要能被稳定地定位成一条路径，API Server 才能记录“这段 spec 是谁写的”。缺 `type` 的节点让路径不稳定，CRD 会在 `NonStructural` condition 里报出来，而不是等到第 6 篇的冲突实验才爆。

因此 CRD 提交之后除了等 `Established`，还要看 conditions 里没有 `NonStructural=True`。`NamesAccepted` 也值得看一眼：plural、singular、kind 与已有资源冲突时，端点不会按你期望的名字出现。实验 2 的 jsonpath 会把这些 type 都打出来。只盯着 `Established`，会漏掉“端点起来了，但 schema 不结构完整”的情况。

自定义对象的 `metadata.generation` 从 1 开始。改 `spec.color` 再读一次，generation 应该变成 2；只 patch status 子资源则不应增加。后一种写法是下一篇的全部内容，这里先不要把 status 写进 Git。Git 里的 Widget 清单只保留 `spec`。控制器和人各写各的子资源，靠的就是第 2 篇那两条 URL，而不是把整份对象来回 apply。下一次写 CRD 时，先把这份清单放进 Git，再单独考虑谁有资格写 status。权限不够时，失败会出现在 status 子资源上，主资源的 spec 仍然能改。把这两条请求分开记在排障笔记里，不要并成同一次失败。

## 动手实验

需要一个集群。没有的话：

```bash
kind create cluster --name controller-demo
```

### 实验 1：先提交 CR，看它失败

把下面两份清单存成 `widget-crd.yaml` 和 `widget.yaml`。

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.demo.example.com
spec:
  group: demo.example.com
  scope: Namespaced
  names:
    plural: widgets
    singular: widget
    kind: Widget
    listKind: WidgetList
  versions:
    - name: v1
      served: true
      storage: true
      subresources:
        status: {}
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                color:
                  type: string
              required:
                - color
            status:
              type: object
              properties:
                ready:
                  type: boolean
```

```yaml
apiVersion: demo.example.com/v1
kind: Widget
metadata:
  name: demo
spec:
  color: blue
  extra: kept-or-pruned
```

先只提交 CRD，然后立刻提交 CR，不要插 wait：

```bash
kubectl apply -f widget-crd.yaml
kubectl apply -f widget.yaml
```

预期：第二次命令失败，大意是找不到 `demo.example.com/v1` 的 `widgets` 资源。若机器很快、CRD 已经 Established，这一步可能偶然成功。把命令再跑一次前，先删掉 CRD 和已经创建的 CR，重新开始，才能看到失败。失败是端点还没就绪，不是 `color` 写错。

### 实验 2：等到 Established 再提交

```bash
kubectl wait --for=condition=Established crd/widgets.demo.example.com --timeout=60s
kubectl apply -f widget.yaml
kubectl get widget demo -o yaml
```

预期：CR 创建成功。看输出里的 `spec`：有 `color: blue`，没有 `extra`。`extra` 不在 schema 里，被裁掉了。`metadata.generation` 应为 1。

再确认 condition：

```bash
kubectl get crd widgets.demo.example.com -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
```

预期里有一行 `Established=True`。若出现 `NonStructural=True`，schema 违反了上面的 structural 规则，按 condition 的 message 改，不要先去改 CR。

### 实验 3：保留未知字段

把 `spec` 的 schema 改成允许一棵不裁剪的子树。只改 CRD 里 `spec.properties` 这一段，完整替换 `widget-crd.yaml` 中 `spec:` 下的 properties（注意缩进与上一份一致）：

```yaml
            spec:
              type: object
              properties:
                color:
                  type: string
                bag:
                  type: object
                  x-kubernetes-preserve-unknown-fields: true
              required:
                - color
```

```bash
kubectl apply -f widget-crd.yaml
kubectl wait --for=condition=Established crd/widgets.demo.example.com --timeout=60s
```

把 `widget.yaml` 的 spec 改成：

```yaml
spec:
  color: blue
  bag:
    note: hello
```

```bash
kubectl apply -f widget.yaml
kubectl get widget demo -o jsonpath='{.spec}{"\n"}'
```

预期：`bag.note` 还在。`bag` 标了 `x-kubernetes-preserve-unknown-fields: true`，未知键不会被裁掉。`color` 旁边若再加一个未声明的键，那个键仍会被裁掉，因为 preserve 只标在 `bag` 上。

### 清理

```bash
kubectl delete widget demo --ignore-not-found
kubectl delete crd widgets.demo.example.com --ignore-not-found
```

集群可以留着。

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| CR 报 the server could not find the requested resource | CRD 尚未 Established，或 group/version/plural 与 URL 不一致 | `kubectl wait --for=condition=Established`；核对 CRD 名字是 `<plural>.<group>` |
| 字段写进去再读出来没了 | 未声明的字段被 pruning 掉 | 补进 schema，或在该子树上设置 `x-kubernetes-preserve-unknown-fields: true` |
| CRD 的 NonStructural 为 True | object 字段或数组元素缺 `type`，或 allOf 用法不满足 structural 规则 | 按 condition message 补 `type`，不要靠保留未知字段绕过 |
| 控制器写的 status 被人的 kubectl apply 覆盖 | 没有启用 status 子资源 | 在该 version 下加 `subresources.status: {}` |
| scope 写成 Namespace | 合法值是 `Namespaced` 或 `Cluster` | 改 CRD。已有对象的 scope 不能靠改一个单词迁移，需要新 CRD |
| kind 能创建，但 `kubectl get widgets` 提示 not found | plural 和你敲的名字不一致，或还在等 discovery | `kubectl api-resources --api-group=demo.example.com` 看真正的 plural。CRD 的 metadata.name 必须等于这个 plural 加上组名 |

## 自测题

1. CRD apply 成功之后，为什么自定义对象仍可能立刻被拒绝？
2. `x-kubernetes-preserve-unknown-fields: true` 保留的是哪一类数据，它是否等于关闭类型校验？
3. 启用 status 子资源之后，对主资源的 PATCH 会不会更新 status？
4. `served` 和 `storage` 可以同时为 true 吗？两个都为 true 的版本可以有几个？

<details markdown="1"><summary>答案</summary>

1. REST 端点要等 `Established` 条件变为 True 且被处理代码观察到之后才开始服务。etcd 里已经有 CRD 对象，不表示 discovery 里已经有这个资源。
2. 它保留 schema 里没有声明的字段，避免被 pruning。节点上如果写了 `type`，类型约束仍然生效。
3. 不会。对主资源的 PUT / POST / PATCH 会忽略 status 的变更。写 status 要走 `/status` 子资源。
4. 可以，本篇的 `v1` 就是这样。`storage: true` 的版本在一份 CRD 里只能有一个，它决定对象在 etcd 中的编码版本。`served: true` 的版本可以有多个。

</details>

## 延伸阅读与参考资料

- [CustomResourceDefinition](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)：structural schema、pruning、`x-kubernetes-preserve-unknown-fields`、scope、`Established`、status 子资源，以及 generation 何时增加。
- [Versions in CustomResourceDefinitions](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definition-versioning/)：storage version 改变后，旧对象不会自动重写。

## 下一篇预告

下一篇用 `kubectl patch --subresource=status` 扮演控制器，看 generation 和 observedGeneration 怎样一起判断“这一版 spec 已经被处理过”。
