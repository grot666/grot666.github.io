---
layout: default
title: Kubernetes 控制器模式与声明式 API
series: k8s-controller
series_title: Kubernetes 控制器模式与声明式 API
---

# Kubernetes 控制器模式与声明式 API

这个系列会先说明 Kubernetes 为什么采用声明式 API，以及控制器如何围绕“期望状态”和“实际状态”工作。随后，我们会依次讨论 reconcile 循环、CRD、conditions、finalizer、Server-Side Apply 和 RBAC，最后实现一个最小控制器，把这些概念串起来。

## 学习路径

1. 理解声明式 API 和 reconcile 循环
2. 认识 API Server 的对象模型，以及 list/watch 如何工作
3. 用 CRD 定义自己的 Kubernetes API
4. 通过 generation、observedGeneration 和 conditions 报告状态
5. 理解 ownerReferences、finalizer 和资源删除流程
6. 使用 Server-Side Apply 管理字段所有权
7. 配置身份、RBAC 和准入控制
8. 实现最小控制器：为 HealthCheck 写入 status、conditions 并处理删除

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "k8s-controller" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 核心概念速查

- **desired state / observed state**：期望状态和实际状态。控制器根据前者调整系统，并通过后者报告当前结果；通常不把 `status` 保存到 Git。
- **reconcile**：检查当前状态，并尝试让它向期望状态靠近的一轮处理。正常执行路径应具备幂等性。
- **level-based / level-triggered**：根据对象当前的完整状态作决定，而不是只依赖某次事件。官方控制器文档描述了这一行为；controller-runtime v0.25.3 的 `Reconcile` 注释中也使用了 level-based 这个说法。
- **uid**：API Server 为对象生成的唯一身份，对象创建后不会改变。
- **resourceVersion**：用于并发控制和 watch 的不透明版本标记，不能把它当作数字比较大小。
- **generation**：表示期望状态变更次数的序号。对于启用了 status 子资源的 CRD，修改 metadata 和 status 以外的内容会让 generation 增加。Pod 是否随 spec 变化，取决于具体字段和 Kubernetes 版本，详见第 2 篇。
- **list/watch**：先 list 出对象的当前集合，再从返回的 resourceVersion 开始 watch 后续变化。遇到 `410 Gone`，说明对应版本已经太旧，需要清空缓存并重新 list。新 kind 上不一定能稳定复现这个场景。
- **status 子资源**：专门用于写入 `status` 的端点。更新主资源时，不应顺带修改 `status`。
- **CRD / Established**：CRD 定义了一种自定义资源。只有当 CRD 的 `Established` 条件变为 `True` 后，API 端点才可用；先创建实例、后等待 CRD 建立的做法不可行。
- **structural schema / pruning**：对象中不符合结构化 schema 的字段通常会被裁掉。`x-kubernetes-preserve-unknown-fields` 只应保留真正需要的未知字段范围。
- **observedGeneration**：标明这条 status 或 condition 对应 spec 的哪一代。如果它小于 `metadata.generation`，说明状态已经过期。
- **condition**：通常至少包含 `type`、`status`、`reason` 和 `lastTransitionTime`。如果 `status` 没有变化，不应刷新 `lastTransitionTime`。
- **ownerReferences**：标明一个对象由谁拥有，例如 Deployment 拥有 ReplicaSet。此时通常应该调整 Deployment，而不是直接修改 ReplicaSet 的副本数。
- **finalizer**：对象进入删除流程后，如果 finalizer 列表不为空，API Server 会继续保留对象。不要随意手动移除它。
- **级联删除**：默认策略是 background，也可以通过 `kubectl delete --cascade=foreground|background|orphan` 指定行为。前台删除时实际使用的 finalizer 字符串，应以当前集群的输出为准。
- **field manager / managedFields**：标识一次写入流程以及它管理的字段，记录由 API Server 自动维护。
- **Server-Side Apply**：在 Apply 时通过 `fieldManager` 声明字段管理者。当另一个管理者拥有的字段要被改成不同值时，会产生冲突；`--force-conflicts` 会强行接管所有权。该功能从 Kubernetes 1.22 起稳定。
- **last-applied-configuration**：client-side apply 把上一次提交的完整配置保存在这个注解中。不要把这种方式和 create/replace 混用。
- **ServiceAccount / TokenRequest**：前者是 Pod 使用的非人类身份，后者可签发有时限且绑定用途的令牌。Pod 被删除后，它挂载的 projected token 会立即失效，不建议继续使用长期 Secret 令牌。
- **Role 与聚合**：新建的 CR 不会自动被默认的 `admin`、`edit`、`view` 角色管理。可以创建带有 `rbac.authorization.k8s.io/aggregate-to-edit` 等标签的 ClusterRole，让权限汇总进默认角色。
- **ValidatingAdmissionPolicy**：Kubernetes 1.30 起稳定。策略必须配合 Binding 才会生效，且 `validationActions` 不能同时指定 `Deny` 和 `Warn`。未通过授权的请求不会进入准入检查阶段。
- **HealthCheck**：本系列用到的示例 CR。`spec.color` 表示期望状态，`status.color` 和 `Ready` condition 表示控制器观察到的实际状态。系列二的 Lua health 检查会读取这些条件，并要求 `observedGeneration` 已经赶上 `generation`。
