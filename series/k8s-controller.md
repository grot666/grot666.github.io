---
layout: default
title: Kubernetes 控制器模式与声明式 API
series: k8s-controller
series_title: Kubernetes 控制器模式与声明式 API
---

# Kubernetes 控制器模式与声明式 API

本系列从声明式 API 的心智模型开始，逐步深入 reconcile 循环、CRD、conditions、finalizer、Server-Side Apply 与 RBAC，最后用一个最小控制器把这些收成可以停掉的进程。

## 学习路径

1. 声明式 API 与 reconcile 循环
2. API Server 的对象模型与 list/watch
3. CRD：自定义 API 的定义方式
4. 状态回写：generation、observedGeneration 与 conditions
5. ownerReferences、finalizer 与删除
6. Server-Side Apply 与 field manager
7. 身份、RBAC 与准入控制
8. 最小控制器：HealthCheck 的 status、条件与 finalizer

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "k8s-controller" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 已覆盖概念与术语表

- **desired state / observed state**：期望状态与实际状态。控制器读前者，写后者，不把 status 放进 Git。
- **reconcile**：把实际状态往期望状态上靠的一次循环。成功路径应当幂等。
- **level-based / level-triggered**：按当前对象做决定，而不是按事件类型。官方控制器文档描述这个行为；level-based 这个词写在 controller-runtime v0.25.3 的 Reconcile 注释里。
- **uid**：API Server 生成的对象身份，创建后不变。
- **resourceVersion**：不透明的并发和 watch 令牌，不能拿来比较大小。
- **generation**：期望状态的序号。CRD 上除了 metadata 和 status，其他变更都会加一。Pod 是否跟随 spec 取决于版本，见第 2 篇。
- **list/watch**：先列出当前集合，再从那个 resourceVersion 接着看。410 Gone 表示版本太旧，必须丢掉缓存重新 list。新的 kind 上不一定能稳定复现。
- **status 子资源**：写 status 的独立端点。主资源写入不应改 status。
- **CRD / Established**：自定义资源的定义。`Established` 为 True 之后端点才提供服务。先提交实例、后等 CRD，会失败。
- **structural schema / pruning**：结构 schema 之外的字段默认被裁掉。`x-kubernetes-preserve-unknown-fields` 只保留你标出的那一块。
- **observedGeneration**：条件或 status 对应的是哪一代 spec。小于 `metadata.generation` 时，条件是过期的。
- **condition**：至少含 type、status、reason、lastTransitionTime。status 没变时，不要刷新 lastTransitionTime。
- **ownerReferences**：子对象属于谁。Deployment 拥有 ReplicaSet，不要直接改那个 ReplicaSet 的副本数。
- **finalizer**：删除标记已经写上之后，列表非空则对象还在。不要随手摘掉。
- **级联删除**：默认 background。`kubectl delete --cascade=foreground|background|orphan`。前台删除时实际的 finalizer 字符串以集群输出为准。
- **field manager / managedFields**：一条写入流程的名字，以及它拥有的字段。由 API Server 维护。
- **Server-Side Apply**：带 fieldManager 的 Apply。值不同且字段属于别人时冲突。`--force-conflicts` 把所有权夺过来。自 1.22 起 stable。
- **last-applied-configuration**：client-side apply 存在注解里的上一份整文件。不要和 create/replace 混用。
- **ServiceAccount / TokenRequest**：Pod 的非人类身份，以及短期绑定令牌。删除 Pod 后，它挂载的 projected 令牌立即作废。Secret 里的长期令牌不推荐。
- **Role 与聚合**：`admin`、`edit`、`view` 不会自动包含新建的 CR。用带 `rbac.authorization.k8s.io/aggregate-to-edit` 等标签的 ClusterRole 补规则。
- **ValidatingAdmissionPolicy**：v1.30 起 stable。没有 Binding 不生效。`validationActions` 的 Deny 与 Warn 不能同时用。授权没过的请求到不了这里。
- **HealthCheck**：本系列的示例 CR。`spec.color` 是期望，`status.color` 和 Ready 条件是观察结果。系列二的 Lua health 将读取这份条件，并要求 `observedGeneration` 追上 generation。
