---
layout: default
title: Argo CD 从会用到懂原理
series: argocd-internals
series_title: Argo CD 从会用到懂原理
---

# Argo CD 从会用到懂原理

这个系列把 Argo CD 当作一个由多个控制器和状态机组成的系统来学习，而不是逐项介绍界面功能。内容从组件模型开始，依次解释集群连接、权限边界、清单生成、状态缓存、diff、Health 与同步，再讨论规模化运行和工程取舍。每一篇都提供可在本地复现的实验；涉及具体工程架构的比较会放在最后，而不会成为前文的背景前提。

## 学习路径

1. 建立组件模型：一次 Git 变更如何经过 repo-server、controller 和目标集群
2. 连接外部集群：理解 cluster Secret、凭据、TLS 和 API 连接
3. 划定管理边界：AppProject、RBAC、仓库凭据与 apps-in-any-namespace
4. 看清清单如何生成：repo-server、Helm、Kustomize 与单仓库多目录
5. 理解状态如何计算：controller 缓存、diff、tracking、Health 与离线语义
6. 追踪一次同步：Application `.operation`、sync options、重试与失败处理
7. 运行在规模下：ApplicationSet 删除语义、多实例冲突与 controller sharding
8. 综合实战：为 FRP + k3s + vCluster 方案选择 push、Agent 或混合架构

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "argocd-internals" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 已覆盖概念与术语表

- **组件职责**：API Server 提供 UI/CLI/API 并执行 Argo RBAC；repo-server 获取仓库并生成期望清单；application-controller 比较、同步并维护状态；Redis 保存可重建的共享缓存，目标 Kubernetes API 才是 live 状态的权威来源。
- **cluster Secret**：管理集群中带 `argocd.argoproj.io/secret-type: cluster` 的 Secret；`server` 指向目标 API，`config` 保存 bearer token、CA、客户端证书及 transport 配置。可达、TLS、认证和授权是四层独立检查。
- **desired / live / status**：desired 是固定 revision 与渲染参数产出的对象；live 是目标 API 经缓存观察到的对象；status 是 controller 持久化的比较、健康、条件与逐资源结论，不是额外的权威状态库。
- **repository / repo-creds**：repository Secret 描述明确仓库并可限定 project；repo-creds 按 URL 前缀补齐凭据。二者只解决“如何连接仓库”，不能替代 AppProject 的源仓库白名单或用户操作授权。
- **AppProject / Argo RBAC / Kubernetes RBAC**：AppProject 限制 source、destination 与资源种类；Argo RBAC 决定谁可调用 Argo API；目标集群的 Kubernetes RBAC 决定 controller 身份可对哪些 verb/resource 进行 list、watch 或写入。三者互不推导。
- **application.namespaces 与 apps-in-any-namespace**：组件配置必须打开可管理的 namespace，AppProject 的 `sourceNamespaces` 必须允许，Argo RBAC 还要匹配包含 project/namespace/application 的对象格式；只创建跨 namespace 的 Application 不会自动放行。
- **清单生成**：repo-server 对 directory、Helm `template` 或 Kustomize `build` 产出 Kubernetes 对象，处理的是 revision、path 与生成参数；它不 apply，也不校验目标权限。destination namespace 只作为 namespaced 对象的默认落点，cluster-scoped 对象不应被写入 namespace。
- **Capabilities / `lookup`**：`Capabilities` 是渲染请求提供的 Kubernetes/API 版本能力集合；Argo 的客户端 Helm template 路径中 `lookup` 通常返回空结果，不能把运行时 Secret、CRD 或其他 live 对象当作可重复生成输入。
- **`manifest-generate-paths`**：声明 monorepo 中能影响某个 Application 生成结果的相对路径，用于优化 webhook 刷新。列表应包含共享 values、base/component、依赖及插件输入；它不改变 source、权限或生成边界。
- **集群缓存、watch 与资源树**：cluster cache 先 LIST、再 WATCH 目标资源；resource tree 从被跟踪对象及其依赖关系构建摘要展示。UI 与 `kubectl` 的差异应结合 `reconciledAt`、`resourceVersion`、watch 日志与刷新结果判断。
- **`resource.respectRBAC`**：限制 controller 对自身缺少 list 权限的资源进行观察；`normal`/`strict` 下“资源不出现在树中”可能是权限过滤，不一定是缓存丢失。
- **diff 与 normalization**：内部比较的是归一化后的 Kubernetes 对象，不是 YAML 文本；`ignoreDifferences`、JSON/JQ 规则、managedFields 管理器和系统默认忽略字段都可排除噪声。需要区分 legacy diff、结构化合并与 server-side diff。
- **tracking / installationID**：tracking annotation 或 label 决定资源属于哪个 Application；同一目标集群存在多个 Argo CD 实例时，`installationID` 进一步区分安装实例，避免同名 Application 误认和冲突。变更跟踪方式或标识通常需要重新同步。
- **Health / Lua / `observedGeneration`**：Sync 表示 desired/live 是否一致，Health 表示 live 的运行结论；自定义资源通常由 Lua 依据当前 generation 的 conditions、reason/type 判断 Healthy、Progressing 或 Degraded。`observedGeneration` 落后时不能沿用旧一代的健康结论。
- **`.operation` / `.status.operationState`**：`.operation` 是一次同步请求；controller 接手后把请求副本、phase、message、revision、逐资源结果、时间与 retryCount 写入 `operationState`。请求被接受、dry-run 成功和真实 API 写入是不同阶段。
- **sync options / retry**：`CreateNamespace`、`SkipDryRunOnMissingResource`、`RespectIgnoreDifferences` 等选项分别改变创建、dry-run 和同步字段语义；retry 的 limit、backoff 与 `refresh` 只是操作级重试策略，不保证回滚，也不应掩盖永久性错误。
- **SSA / field manager**：`ServerSideApply=true` 由 API Server 合并字段并维护 `managedFields`；field manager、`fieldsV1` 与冲突所有权决定谁管理字段。它影响真实 apply，不能仅理解为另一种 diff 或随意强制覆盖。
- **ApplicationSet deletion**：ApplicationSet 生成 Application，application-controller 才部署工作负载。ownerReference、资源 finalizer、`--cascade=orphan` 与 `preserveResourcesOnDeletion` 分别作用于“父子对象”和“已部署资源”，保留 Application 不等于保留其资源，反之亦然。
- **controller sharding**：sharding 按 cluster 分配 application-controller 的管理范围，可降低实例间负载，但不会把单个高基数集群的 watch、缓存和 reconcile 成本自动切小；repo-server、Redis、目标 API 与生成器仍有各自瓶颈。
- **push / Agent**：集中式 push 由控制面持有目标 API 连接并执行调和；Agent pull 由 workload agent 主动连接 principal，并在边缘运行其所需的最小 Argo CD 组件。Agent 不消除本地 Git/镜像、凭据、缓存、升级和断链恢复问题，选型需以信任边界与故障域验收。
