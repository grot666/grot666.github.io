---
layout: post
title: "Argo CD 从会用到懂原理 · 第7篇：ApplicationSet 与规模化边界"
date: 2026-12-25
author: yucheng YAN
tags: ["argocd-internals", "Argo CD", "ApplicationSet", "scale"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 7
description: "ApplicationSet 负责生成 Application，不等于负责部署；规模化的真正边界是所有权、删除语义、追踪标识、分片与缓存观察范围。"
---

## 学习目标

- 分清 generator、template、ApplicationSet controller 与 application-controller 的职责。
- 读懂 ownerReference、finalizer、孤儿删除和 `preserveResourcesOnDeletion` 的组合后果。
- 识别多实例追踪冲突、控制器分片与缓存/watch 成本。
- 能用 kind 复现 Application 的生成、保留和删除，而不误删工作负载。

## 前置知识

默认已了解前文的 Application 状态机、cluster Secret、repo-server、diff、tracking 与 sync。本文以 Argo CD v3.5.x 为基线，Kubernetes 实验范围为 1.36–1.37；“实验成功生成 Application”不表示已经渲染或同步业务清单。命令在 WSL2 中运行，需先安装 `kind`、`kubectl`，且 Docker/WSL 容器运行时可用。

## 引子

一份 `ApplicationSet` 改名，会造成 10 个 Application 更新；一个 generator 多产出 1,000 行，会造成 1,000 个控制器对象；删除父对象，又可能继续删除命名空间中的工作负载。规模化不是把“应用数量”乘一个副本数，而是识别每一步观察多少对象、谁拥有哪个对象、一次错误能传播多远。

## 正文

### 三层对象，三种所有权

ApplicationSet controller 是 Kubernetes controller。generator 只把数据源变成参数集：List 来自固定元素，Cluster 来自 Argo CD 保存的集群 Secret，Git/OCI 来自仓库或制品，Matrix/Merge 组合参数。template 再把每组参数渲染成完整 `Application`。最后由 application-controller 执行 diff、cache、sync、health；ApplicationSet controller 本身不替它下发工作负载。

可以把链路记为：`数据源 → generator 参数 → template/Application → 应用 reconcile`。生成结果的名字必须全局唯一到其所在命名空间；Matrix 或 Merge 不是调优开关，而会放大参数组合。生成 Application 后，controller 会给它写回指向父 ApplicationSet 的 ownerReference，并持续对账。修改 template 会更新子 Application；generator 失去某组参数会删除对应子对象。

这里还存在两层“所有权”判断。ApplicationSet 的 ownerReference 决定 Application 生命周期；Application 的 resource tracking 决定集群资源由哪个 Application 比较和可能 prune。前者不能证明后者，反过来也不行。v3.5.0 文档默认使用 annotation tracking；若同一集群由多个 Argo CD 实例管理，`installationID` 用于在追踪标识中区分实例，避免同名 Application 或共享标签碰撞。使用 `label` 的 63 字符限制和外部工具共写标签也是碰撞来源。

generator 的职责边界也值得逐项确认。List/Cluster/Git 生成的参数来源不同，但都应被视为不可信输入：参数可能包含名称冲突、空值、危险路径或意外增长。若开启 Go template，应固定 `missingkey=error`，让缺字段立即失败，而不是用空字符串悄悄生成另一个 Application。模板中的 `metadata.name`、destination server/namespace、AppProject 也应由平台约束；只校验最终 YAML 仍可能太晚，因为重复名称已经意味着两个参数集合竞争一个子对象。

调和并非“对每次 Git 提交逐行执行”。controller 比较 generator 本次产生的期望集合与已经存在的 Application 集合，再执行创建、更新或删除。人工修改生成的 Application 会在下一次对账中由 ApplicationSet 再改回来；应保留 ApplicationSet 为该字段的单一写入者。特殊字段确实需要人工覆盖时，应先阅读控制器的修改策略，选择忽略更新或字段级 `override`，而不是依赖“控制器暂时没处理到”。

大规模来源要限制基数并建立审批门槛。Cluster generator 会随 cluster Secret 的增删而改变结果；Git directory/files generator 会随仓库结构改变结果；SCM、Pull Request 或 Plugin generator 还引入外部 API 的配额、延迟和认证失败。一次外部接口短暂返回不完整集合，可能被误判成大量删除。因此运营规则应区分“没有数据”“数据为空”和“请求失败”，并对集合删除数量设置人工阈值或 progressive rollout。模板变更先在少量 list 元素验证，再扩大所有租户，避免单次提交同时改变命名、路径和目标。

### 删除语义：先问“删 Application”，再问“删资源”

v3.5.0 中，默认生成的 Application 带 `resources-finalizer.argocd.argoproj.io`。父对象正常级联删除时，ownerReference 会删除子 Application；Argo CD 再用资源 finalizer 处理已部署资源。`syncPolicy.preserveResourcesOnDeletion: true` 的作用是**不给生成的 Application 加资源 finalizer**，从而在该 Application 被删除时保留部署资源；它不阻止 ownerReference 删除 Application，也不是 ApplicationSet 的暂停键。

| 操作 | Application | 已部署资源 |
|---|---|---|
| 正常删除父，preserve=false | 随父删除 | Argo CD 执行删除 |
| 正常删除父，preserve=true | 随父删除 | 保留（Application 的资源 finalizer 不存在） |
| `--cascade=orphan`，preserve=false | 保留 | 删除子 Application 时仍会删除资源 |
| `--cascade=orphan`，preserve=true | 保留 | 后续删除 Application 时仍保留资源 |

所以“孤儿删除”只切断第一段父子关系；需要真正保留集群资源时，必须检查最终 Application 的 finalizers。`syncPolicy` 中的 `applicationsSync` 又控制 create/update/delete 权限范围，删除 ApplicationSet 时 Kubernetes ownerReference 仍需单独推演。它们不是互换选项。

### 多实例、分片与爆炸半径

一个 HA 安装中的多个进程不等于多个独立 Argo CD 安装。前者应共享协调机制；后者若同时写同一控制集群、同名 Application、同一个 destination，才是所有权冲突。先划定独立的安装标识、Application 命名空间、AppProject、目标集群和仓库凭据，再增加副本。若共享目标集群，使用不同 `installationID` 并保证 tracking annotation 迁移可控。

Application controller 分片以 cluster 为单位分配，默认 legacy/hash，v3.5.0 源码 `controller/sharding/cache.go` 还支持 round-robin；CLI 可显示分布。应用集中在一个大集群时，增加 shard 并不会把这个单集群的全部对象拆给多个 controller，后续成本仍取决于该集群的 watch、缓存和应用对象。动态分布是 alpha，不应把“可自动重分配”当成稳定容量保证。

多实例与多副本的故障表现不同。HA 副本之间若协调失效，可能让同一 Application 被重复对账；操作仍应幂等，但队列、API 限流和同步锁会制造可见抖动。独立 Argo CD 实例若各自合法拥有不同 AppProject，问题常不是选举，而是目标资源的追踪标识相互覆盖。上线前应分别执行同实例 controller 滚动、跨实例同名 Application、跨实例不同 `installationID` 三类测试，并确认删除一个实例时不会带走另一个实例的 live resource。

界面告警也要按边界分类。控制面集群只影响自定义资源和权限存储；repo-server 故障通常先表现为 manifest generation error；目标 API 故障先使 live state 不可获取；单个 shard 故障则可能只让一组 cluster 停止 refresh。不要对所有 Unknown 给同一个告警优先级。平台值班手册应记录每个状态对应的组件、日志查询、恢复目标和是否可自动重试，这样容量问题才不会被误诊为仓库问题。

成本至少有四类：ApplicationSet 读取生成器源；controller 维护 Application 缓存；repo-server 重复渲染；目标集群 watch 缓存 live object。大量 Application 指向同一巨大集群，会把资源事件放大成多个 reconcile，Redis 只是可重建 cache，不是权威真相。降低 blast radius 的方法是缩小每个项目/控制实例的集群、命名空间和资源种类范围，批量 rollout generator 变更，避免把敏感字段偷偷放进全局 template。

缓存的单位决定爆炸半径。目标集群 watch 到资源变化后，controller 还需要把资源与 Application 的追踪标识关联，再重新计算 sync/health；这不是单纯的一次对象读取。若许多 Application 持有相同 destination，某个高频资源会触发重复比较；若一个 Application 拥有数万资源，单次 reconcile 会拉长队列等待。repo-server 的渲染输入仍可相同，但仓库刷新、Helm values、Kustomize overlay 和插件进程会单独消耗 CPU、内存与网络。

因此容量实验至少记录：生成器参数数、Application 数、目标集群数、每个 Application 的 live object 数、repo-server 渲染时延、controller 队列深度、reconcile p95、API/etcd 的 list/watch 压力。不能只观察 Pod CPU。分片只切分 controller 的管理集合，不能减少 Git 仓库变化次数；ApplicationSet 批量限制也不能替代对 repo-server 的并发控制。若一个 cluster Secret 错误导致整组删除，最先利用的应是删除保护和集合预检查，而不是再增加 controller 副本。预检查可以比较旧、新参数集合的名称、目标数和删除占比，超过阈值就暂停变更；恢复时先补齐只读观测，再逐步提升波次。对于自主注册集群，cluster Secret 的标签变化也属于 generator 输入，审计记录中应同时保留变更操作者、旧 Secret 摘要和受影响 Application 名单。这样排障时才能区分“生成器真的删掉目标”和“只是一名实例暂时看不到数据”。

此外，tracking annotation 的迁移本身会改变对象集合。切换资源追踪方式后，现有资源要重新 sync 才会落新标识；切换途中禁止同时 prune 和删除集合，否则同一个对象可能被旧实例视为孤儿、被新实例视为新资源。生产变更应先观察识别结果，再允许 prune，最后才清理弃用标签。

## 动手实验

在 WSL 中执行；实验只生成 Application，不启用 automated sync，因此不会部署 guestbook。

```bash
set -euo pipefail
KIND_NODE_IMAGE=${KIND_NODE_IMAGE:-kindest/node:v1.36.0}
kind create cluster --name argocd-scale-07 --image "$KIND_NODE_IMAGE"
kubectl config use-context kind-argocd-scale-07
# 若验证 1.37 基线，启动前设置 KIND_NODE_IMAGE=kindest/node:v1.37.0。
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/manifests/install.yaml
kubectl -n argocd wait --for=condition=Available deployment --all --timeout=180s
```

创建默认删除和保留资源两份集合，注意 Liquid raw 包裹只服务本文档渲染：

{% raw %}
```yaml
# 文件直接写在当前目录
cat > applicationsets.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: {name: default-delete, namespace: argocd}
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - list:
      elements: [{tenant: blue}]
  template:
    metadata: {name: 'default-{{.tenant}}'}
    spec:
      project: default
      source: {repoURL: 'https://github.com/argoproj/argocd-example-apps.git', targetRevision: f58c7ed8cfe28ad70701c5923fdbd0154388ea9f, path: guestbook}
      destination: {server: 'https://kubernetes.default.svc', namespace: default}
---
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: {name: preserve-delete, namespace: argocd}
spec:
  goTemplate: true
  syncPolicy: {preserveResourcesOnDeletion: true}
  generators:
  - list:
      elements: [{tenant: green}]
  template:
    metadata: {name: 'preserve-{{.tenant}}'}
    spec:
      project: default
      source: {repoURL: 'https://github.com/argoproj/argocd-example-apps.git', targetRevision: f58c7ed8cfe28ad70701c5923fdbd0154388ea9f, path: guestbook}
      destination: {server: 'https://kubernetes.default.svc', namespace: default}
EOF
kubectl apply -f applicationsets.yaml
for i in $(seq 1 90); do
  count=$(kubectl -n argocd get app --no-headers 2>/dev/null | wc -l)
  [ "$count" -eq 2 ] && break
  sleep 1
done
test "$count" -eq 2
kubectl -n argocd get app -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name,FINALIZERS:.metadata.finalizers
```
{% endraw %}

典型输出中 `default-blue` 的 FINALIZERS 含 `resources-finalizer.argocd.argoproj.io`，`preserve-green` 为空；OWNER 分别为两个 ApplicationSet。再做孤儿删除：

```bash
kubectl -n argocd delete applicationset preserve-delete --cascade=orphan
kubectl -n argocd get app preserve-green -o custom-columns=NAME:.metadata.name,FINALIZERS:.metadata.finalizers
kubectl -n argocd delete app preserve-green
kubectl -n argocd delete applicationset default-delete
kubectl -n argocd get app
```

最后删除实验文件和集群，输出含 `cluster "argocd-scale-07" deleted`：

```bash
rm -f applicationsets.yaml
kind delete cluster --name argocd-scale-07
```

## 常见误区与排障

| 现象 | 先检查 | 判断与处理 |
|---|---|---|
| 子 Application 不出现 | ApplicationSet status、controller 日志、generator 校验 | 先修 generator/template；application-controller 此时尚未接到对象 |
| 修改 template 无效 | 参数是否稳定、名称是否冲突、`applicationsSync` | 名称冲突会让多组参数竞争；update 若被限制应调整策略 |
| 删除后仍有工作负载 | ownerReference、Application finalizer、`Prune=false` | orphan 只断开父子；preserve 取决于资源 finalizer 是否存在 |
| 分片后仍慢 | 是多个集群还是一个高基数集群 | cluster 是分片单元，先减少单集群资源/watch 范围 |
| Unknown/OutOfSync | cache、repo-server、目标 API/watch | 分层定位，cache 是可重建观察，不是 live truth |

## 自测题

<details markdown="1">
<summary>1. ApplicationSet controller 会直接渲染并同步 Deployment 吗？</summary>
答案：不会。它渲染 Application；repo-server 与 application-controller 继续完成清单和集群调和。</details>

<details markdown="1">
<summary>2. `--cascade=orphan` 之后删除 Application，preserve=false 会怎样？</summary>
答案：Application 仍有资源 finalizer，删除它时 Argo CD 仍处理其追踪资源。</details>

<details markdown="1">
<summary>3. 两实例使用同名 Application、annotation tracking 是否天然安全？</summary>
答案：不是。仅配置不同 `installationID` 并重新同步，才让 managed-resource 追踪可区分；还要隔离权限和目的集群。</details>

<details markdown="1">
<summary>4. 100 个 shard 能否缩短一个巨大集群的对象缓存时间？</summary>
答案：不能保证。cluster 是分片单元；需先减少该集群的管理对象、应用与 watch 范围。</details>

## 延伸阅读与参考资料

已核对的官方资料（均按 v3.5.0 固定）：

- [ApplicationSet 概览](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/index.md)
- [Application 删除与 preserveResourcesOnDeletion](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Application-Deletion.md)
- [控制 Application 修改](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Controlling-Resource-Modification.md)
- [High Availability 与 controller sharding](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/high_availability.md)
- [动态集群分布（alpha）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/dynamic-cluster-distribution.md)
- [Resource tracking](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/resource_tracking.md)
- [分片源码 `controller/sharding/cache.go`](https://github.com/argoproj/argo-cd/blob/v3.5.0/controller/sharding/cache.go)
- [实验所用 guestbook 的固定提交](https://github.com/argoproj/argocd-example-apps/tree/f58c7ed8cfe28ad70701c5923fdbd0154388ea9f/guestbook)

## 下一篇预告

下一篇不再扩展功能清单，而把网络、信任、凭据、缓存、重试和故障域收成一个决策框架，比较传统集中式推送与 Argo CD Agent 的已验证 pull 能力。
