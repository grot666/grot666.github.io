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

上一篇分析了内置 Deployment 的对象结构，也说明了 status 子资源使用另一条 URL。这一篇将沿用同一套对象模型，注册一个自定义资源类型。目前还不涉及控制器；控制器要到第 8 篇才会实现。本文只让 API Server 接受并校验这种对象。

## 引子

假设 GitOps 仓库中新增了一个 `kind: Widget`。流水线一次 apply 同时提交 CRD 和 CR，CR 却返回 `the server could not find the requested resource`；几秒后重试，操作又成功了。

这并不代表 CR 的 schema 有错。CRD 对象可以先写入存储，但服务这个 group/version 的 HTTP 端点要等 CRD 进入 `Established` 后才会出现。官方文档指出，端点创建可能需要几秒，只有 `Established` 变为 True 并被处理代码观察到后，端点才会开始服务。最可靠的检查方式，是查看 API Server 的 discovery 中是否已经出现该资源。

## 正文

### CRD 登记的是资源，不是控制器

CustomResourceDefinition 本身是集群级对象，不属于任何命名空间。它所定义的自定义对象可以是命名空间级或集群级，具体由 `spec.scope` 的 `Namespaced` 或 `Cluster` 决定。删除命名空间时，其中的命名空间级自定义对象也会一起删除，这一点与内置对象一致。

一份最小可用的 CRD 需要明确四类信息：

| 字段 | 作用 |
|---|---|
| `spec.group` 与 `metadata.name` | 组名。CRD 的名字必须是 `<plural>.<group>` |
| `spec.names` | plural、singular、kind。kind 是对象里的 `kind` |
| `spec.scope` | 自定义对象是 Namespaced 还是 Cluster |
| `spec.versions[]` | 这个组下提供哪些版本。`served: true` 的版本可以被请求；恰好一个 `storage: true` 的版本是写入 etcd 的编码 |

本文只定义一个 `v1` 版本，并让它同时作为 `served` 和 `storage` 版本。在多版本场景中，对象会按照当时的 storage version 写入；storage version 变更后，已有对象不会自动转换，只有新建或再次更新的对象才会使用新的 storage version。读取时，客户端通过 URL 中的版本请求数据，API Server 会在需要时执行转换。转换策略（`None` 或 Webhook）属于版本化配置的内容；没有第二个版本时，不要凭空配置 webhook conversion。

### structural schema：没有 type 的字段不算数

CRD 使用 OpenAPI v3 schema 做校验，Kubernetes 还要求 schema 满足 structural schema 约束。日常开发中，最需要记住以下三条：

1. 根、object 的每个声明过的字段、array 的元素，都要有非空的 `type`。例外是标了 `x-kubernetes-int-or-string: true` 或 `x-kubernetes-preserve-unknown-fields: true` 的节点。
2. 出现在 `allOf` / `anyOf` / `oneOf` / `not` 里的字段，在这些逻辑组合之外也要声明一次。
3. 若 schema 里写了 `metadata`，只允许限制 `metadata.name` 和 `metadata.generateName`。

违反这些规则会在 CRD 上产生 `NonStructural` condition，而不是等到提交 CR 时才给出含糊的错误。因此，CRD apply 成功只代表对象已被接收，还需要继续检查 conditions。

默认情况下，schema 中未声明的字段会在所有版本中被裁剪（pruning）。若希望在某棵子树中保留未知字段，可以在对应节点设置 `x-kubernetes-preserve-unknown-fields: true`。文档以 `json` 字段为例：设置后，该字段可以存放任意 JSON。如果同时声明 `type: object` 和部分 `properties`，这些已声明的子树仍会正常裁剪，未声明的同级兄弟字段则继续保留。

这并不等于“关闭校验”。标记了 preserve 的节点仍受已声明 `type` 的约束；该选项只决定 API Server 是否保留未声明的键。如果控制器依赖某个没有写进 schema 的字段，该字段可能在写入时被删除，reconcile 将永远看不到它。

### status 子资源把两条写入分开

在版本上声明 `subresources.status: {}` 之后，自定义资源就有了上一篇说过的那两条 URL。CRD 文档的原意是：

- 对 `/status` 的 PUT 只采纳 status，其余改动忽略，也只校验 status。
- 对资源本身的 PUT / POST / PATCH 忽略对 status 的改动。

于是人可以改 `spec`，控制器可以改 `status`，两边不会互相覆盖整份对象。没有这个子资源时，任何一次完整更新都可能把对方刚写的 status 用旧副本盖掉。第 4 篇的 `observedGeneration` 依赖于“status 写入不增加 generation”。generation 的规则也写在同一节：除了 `.metadata` 和 `.status`，其他变更都会让 `.metadata.generation` 加一。

### Established 是端点，不是 etcd 里有这份 CRD

CRD 写入成功，并不代表 REST 路径已经可用。文档说明，这个过程可能需要几秒；只有 `Established` 为 True 并被处理代码观察到后，端点才会开始服务。因此，“创建 CRD 后立即 apply CR”可能失败，这不是脚本运行得不够快，而是资源端点尚未就绪。

`kubectl wait --for=condition=Established` 等的就是这个 condition。等 discovery 里出现该资源是文档认为可靠的办法；`kubectl wait` 是在等 CRD 对象上的 condition，和 discovery 缓存刷新仍可能有极短的间隙。实验里如果 wait 已经成功、第一次 apply CR 仍报 not found，再立即重试一次。若持续失败，看的是 CRD 的其他 condition，而不是再等同一个 Established。

```mermaid
flowchart LR
  A[apply CRD] --> B[etcd 中有 CRD 对象]
  B --> C{Established?}
  C -->|否| D[apply CR：资源不存在]
  C -->|是| E[discovery 出现端点]
  E --> F[apply CR：按 schema 校验并裁剪]
```

图中，资源不存在的失败发生在端点出现之前；schema 校验则发生在端点可用之后。排障时不要把这两类错误混为一谈。

### 多版本只改 apiVersion，不会把旧对象重写一遍

只有一个版本时，上述 CRD 已经足够。一旦 `spec.versions` 中包含两个 served 版本，就需要考虑存储版本和格式转换。

版本化文档指出，对象写入时会按照当时的 storage version 保存到 etcd。如果之后把 storage version 切换到另一个版本，已有对象不会自动转换；只有新建或再次更新的对象才会按新的 storage version 写入。任一对象在某一时刻只会使用一个 storage version 编码，未曾被指定为 storage version 的版本中不会存有对象。

转换策略分为两类。`None` 假定各版本的 schema 相同，只把自定义对象的 `apiVersion` 改为客户端请求的版本，并可能依据 schema 裁剪未知字段；如果 schema 确实不同，就需要使用 Webhook，由外部服务执行转换。如果只把策略设为 Webhook，却没有相应服务，读取旧对象就会失败。本系列第 8 篇只使用一个版本，避免在控制器尚未实现时先引入转换服务。

除了查看 `Established`，还可以直接查询 discovery 来判断端点是否就绪：

```bash
kubectl api-resources --api-group=demo.example.com
```

CRD 刚 apply 时，如果这条命令还没有列出 `widgets`，不要把 CR 的失败归因于 schema。等 `kubectl api-resources` 能列出该资源后，再检查校验和裁剪问题。

### 为什么 schema 必须结构完整

structural 规则看似只是校验器的严格要求，实际上也是后续使用 Server-Side Apply 的前提。字段必须能稳定定位到具体路径，API Server 才能记录“这段 spec 是谁写的”。缺少 `type` 的节点会让路径无法稳定解析，CRD 会通过 `NonStructural` condition 报告，而不必等到第 6 篇做冲突实验才暴露。

因此，提交 CRD 后除了等待 `Established`，还要确认 conditions 中没有 `NonStructural=True`。也值得检查 `NamesAccepted`：如果 plural、singular 或 kind 与已有资源冲突，端点就不会以预期名称出现。实验 2 的 jsonpath 会打印这些 condition type。只关注 `Established`，可能漏掉“端点已经建立，但 schema 不符合 structural 要求”的情况。

自定义对象的 `metadata.generation` 从 1 开始。修改 `spec.color` 后再读取，generation 应增加到 2；只 patch status 子资源则不会增加。后一种操作将在下一篇详细说明，这里先不要把 status 写进 Git。Git 中的 Widget 清单只保留 `spec`。人与控制器通过第 2 篇介绍的两条 URL 分别写入，而不是反复 apply 整份对象。下次编写 CRD 时，可以先把这份清单纳入 Git，再单独考虑谁有权写 status。权限不足时，失败通常发生在 status 子资源请求上，主资源的 spec 仍然可以修改；排障记录也应将两类请求分开。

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

预期第二条命令会失败，提示找不到 `demo.example.com/v1` 下的 `widgets` 资源。如果机器速度较快、CRD 已进入 Established，这一步也可能意外成功。若要再次观察失败，先删除已创建的 CR 和 CRD，再从头执行。这里的失败表示端点尚未就绪，并不是 `color` 字段写错。

### 实验 2：等到 Established 再提交

```bash
kubectl wait --for=condition=Established crd/widgets.demo.example.com --timeout=60s
kubectl apply -f widget.yaml
kubectl get widget demo -o yaml
```

预期 CR 会成功创建。输出中的 `spec` 应包含 `color: blue`，但不包含 `extra`，因为后者未在 schema 中声明，已被裁剪。`metadata.generation` 应为 1。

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

预期 `bag.note` 仍然存在。由于 `bag` 设置了 `x-kubernetes-preserve-unknown-fields: true`，其中的未知键不会被裁剪。如果在 `color` 同级加入一个未声明的键，该键仍会被裁剪，因为 preserve 只作用于 `bag`。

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
