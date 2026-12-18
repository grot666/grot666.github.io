---
layout: post
title: "Fleet 规模的 GitOps · 第7篇：工程决策与迁移收口"
date: 2027-01-14
author: yucheng YAN
tags: ["fleet-gitops", "GitOps", "Kubernetes", "Argo CD", "edge"]
series: "fleet-gitops"
series_title: "Fleet 规模的 GitOps——边缘集群与控制面工程"
series_order: 7
description: "把 Fleet 规模 GitOps 收敛为可审计的连接、隔离、状态、凭据、控制器和删除决策，并给出迁移与验收顺序。"
---

## 学习目标

- 将连接方向、控制面隔离、状态新鲜度和凭据生命周期拆成独立决策。
- 选择集中式 push、Agent pull 或分区控制面，而不是由产品名直接决定架构。
- 为大批删除、断链、轮换和控制器故障定义 blast radius、SLO 与 runbook。
- 通过一条可逆迁移序列验证 Kubernetes、Argo CD、FRP 与 vCluster 的组合。

## 前置知识

本文综合控制器 reconcile、Kubernetes API、Argo CD、FRP 反向连接和 vCluster 隔离系列。Git 保存期望配置，Kubernetes API 保存 live 对象，控制器缓存只代表某次观测；三者不可互相冒充。Argo CD Agent 会把 reconcile 放到 workload cluster，并由 agent 主动连接 principal；它不是“中央控制器无需本地组件”的缩写。本文不假设组件兼容版本，实施前必须将选定镜像、CRD 和升级路径固定到版本矩阵。

## 引子

控制面只显示一个绿色状态时，运维无法判断它来自刚读取的 API、几分钟前的本地缓存，还是断链前最后一次上报。Fleet 工程的目标不是让图上更少一跳，而是让每个绿色都有时间、身份、数据来源和失败后的处置路径。

## 正文

Fleet 架构不是一张网络拓扑，而是一组可以失败且可以审计的边界。先确定：谁能连接谁、谁拥有写权限、状态最多落后多久、凭据何时失效、控制器按什么分片、一次错误最多删除多少资源。只有这些答案都能进入监控与 runbook，才应增加隧道、Agent 或虚拟控制面。

### 三种参考架构

**A. 分片的集中 push。** 中央 Argo CD 持有各集群连接数据，通过受限 kubeconfig 或 exec 身份访问 API Server；application-controller 按集群或 instance 分片，repo-server 按渲染容量扩容。它适合网络内控较好、站点数量可预估、团队愿意集中运维的环境。优点是升级与审计集中；代价是中央持有的连接凭据与 watch 缓存形成共同故障域。

**B. Agent pull。** workload cluster 的 Argo CD agent 主动连接 control-plane principal，本地控制器完成 reconcile。它适合 API Server 不向控制面开放、链路长距离或间歇性的场景，但每个边缘仍需 Git/镜像、controller、缓存、证书与升级能力。principal 恢复后要能补偿最新配置与状态，不依赖逐事件重放。

**C. 按信任域分区。** 每个区域、客户等级或网络域拥有独立 Argo CD instance；Agent 可用于其边界内出站连接，vCluster 只用于确有独立 API、RBAC 或 CRD 生命周期的控制面隔离，FRP 只用于少量明确端口的传输补洞。它牺牲统一性，换取凭据与批量操作的天然分片。若 vCluster 共享 worker 节点，不能把它表述为不可信租户的硬安全边界。

### 工程决策矩阵

| 决策项 | A 集中 push | B Agent pull | C 分区控制面 |
| --- | --- | --- | --- |
| 集群传输 | 中央到 API，通常 mTLS/TLS | edge agent 到 principal 的出站长连接 | 每个信任域自定；隧道仅覆盖明确缺口 |
| push/pull | 中央 pull Git 后 push API | 配置经出站连接，本地 reconcile | 域内可 push/pull，跨域不共享写路径 |
| 控制面隔离 | 实例共享，靠 project/RBAC/目标限制 | central principal 与 local Argo CD 分离 | 按区域或租户硬分实例；vCluster 按需隔离 API |
| 网络信任 | API endpoint 与中央 proxy/CA | 不要求中央入站 API；信任 agent/principal | 分区 CA、Secret、白名单互不自动信任 |
| 状态新鲜度 | live API 优先；Redis/内存可重建 | 本地 live 最新，汇聚状态带 observed time | 每域定义本地与上报两套延迟 |
| 凭据轮换 | cluster credential 分批、可独立吊销 | agent 证书与 Git/registry credential 分层轮换 | 每域拥有独立密钥域，避免跨域模板共享 |
| 控制器分区 | 按 cluster shard、容量和队列分配 | 每个 spoke 本地 controller；principal 负责汇聚 | 故障域与控制器 ownership 一一对应 |
| 批量删除 | ApplicationSet/自动化必须有 count、dry-run、窗口 | 本地删除与中央配置删除分两阶段 | 先小分区，再跨域；单域上限即 blast radius |
| runbook | 统一排障，但中央事故面较大 | 分离链路、本地 reconcile、状态上报三类手册 | 每域 owner、值班和恢复顺序明确 |
| SLO | render、API compare、sync 成功与中央恢复 | local reconcile、连接可用、上报延迟分开计量 | 聚合前先验证域内 SLO，禁止“平均值变绿” |

### 决策树

```mermaid
flowchart TD
  A[控制面能否受限访问目标 API] -->|能| B{中央凭据与故障域可接受吗}
  A -->|不能| C[验证 Agent 出站方案或域内控制面]
  B -->|可接受| D[集中 push，并按 cluster sharding]
  B -->|不可接受| E[按信任域拆实例]
  C --> F{断链时仍须 reconcile 吗}
  F -->|是| G[Agent 本地控制器；验证 Git/镜像可达]
  F -->|否| H[冻结变更并显式标记状态陈旧]
  D --> I{需要独立 API/RBAC/CRD 生命周期吗}
  E --> I
  G --> I
  I -->|是| J[验证 vCluster 的 worker 模型与权限边界]
  I -->|否| K[保持物理集群命名空间/RBAC 边界]
  J --> L{只差少量端口可达性吗}
  K --> L
  L -->|是| M[验证 FRP 路由、mTLS/认证与轮换]
  L -->|否| N[修复 DNS、防火墙、代理或双栈路径]
```

树的终点不是“买哪个产品”。FRP token 只认证隧道端点，不能替代 Kubernetes ServiceAccount、Agent 或 Git 凭据；vCluster 的独立 API 也不自动解决网络可达。每增加一层，都要新增一个 SLO、一个吊销动作和一个回滚动作。

### 状态新鲜度、控制器分区与 blast radius

状态必须标明来源。仓库 revision 只表示期望版本，Kubernetes UID/resourceVersion 只表示某次 live 读取，controller 的 generation 与 observedGeneration 表示调和是否追上输入；Agent 或聚合层再加入“上报时间”。界面至少给出最后 live 成功时间和断链持续时间，不能把旧缓存复用为新的 Health。若 5 分钟内无法刷新状态，应显示 stale 或 Unknown，并禁止依赖该状态触发自动删除。

控制器 partitioning 先按故障域，再按容量。集中式部署可按 cluster shard 限制每个 controller 的 watch 集合；Agent 部署天然把 reconcile 落到各 workload，但 principal、仓库解析和 registry 仍可能共享。分区键应能追溯到配置 owner，且扩容、滚动升级和重建时不会让两个控制器同时获得同一对象的写权。调度达到队列高水位时先阻止新增集群，不能通过盲目加 worker 放大 Git 请求。

批量删除应采用“选择、确认、执行、核验”四段门。生成阶段输出候选集合和业务 owner；确认阶段比较 selector 命中数、最近状态新鲜度、备份点和恢复时间；执行阶段设置单窗口上限并从 canary 开始；核验阶段用 UID 和应用事务证明目标已消失且无越界删除。需要特别禁止按 stale 状态删除、把空生成结果直接解释成删除全部，以及在同一变更同时切换 generator、revision 和 controller。恢复时先恢复权威清单，再允许 controller reconcile，避免人手和自动化争抢对象。

### SLO 与 runbook 合同

SLO 不能只有“应用 Healthy 百分比”。至少记录：Git revision 解析延迟、manifest render 成功率、live compare 延迟、sync 成功率、边缘本地 reconcile 恢复时间、状态上报最大落后，以及凭据轮换完成时限。每个指标携带 cluster、Application、controller shard、凭据版本和 error family；跨域平均值只能用于容量趋势，事故判定仍按区域与单点故障域计算。

runbook 采用从外到内的检查顺序：先确认 DNS/TLS/连接方向，再确认身份与 RBAC，再确认 Git 与 registry，随后看 render、live compare、sync/finalizer，最后核对中央汇聚。每一步只有一个入口证据和一个退出条件，例如“新凭据可授权但旧凭据被拒绝”，不能写成“重启控制器再试”。事故后保留请求 ID、revision、UID、时间线、删除/轮换批次和回滚结果，便于验证 SLO 是否被状态延迟掩盖。

### 迁移与验证顺序

1. **建立清单**：导出集群、Application、project、repo、credential、目标 revision、controller ownership，禁止把正在运行的资源当唯一清单。
2. **固定真相**：对每个对象记录 desired revision、UID、resourceVersion、generation、observedGeneration 与采集时间；声明状态新鲜度阈值。
3. **镜像身份与权限**：新控制面先只读连接，执行 `kubectl auth can-i`，验证目标 namespace/kind，不授予 cluster-admin。
4. **搭建并观测**：用单个非关键集群验证 render、compare、sync、health、重连和状态上报；旧控制器先停自动写，不同时拥有同一资源。
5. **灰度切换**：1 个 cluster → 5% → 25% → 全部，每阶段覆盖一个完整观察窗口、证书轮换和计划内断链。
6. **删除保护**：先禁用 prune/自动删除，评估匹配数量；批量删除先在空目录或金丝雀 selector 上运行 dry-run，并设置单位窗口最大数量。
7. **故障注入**：分别断 Git、registry、DNS、API、principal、FRP 和 controller；确认界面不会把旧缓存显示为新状态，runbook 能定位单一层。
8. **凭据切换与退役**：新证书验证后再吊销旧凭据，保留回滚窗口；最后删除 cluster Secret、agent 注册、路由、监听端口和离线备份。

迁移决策模板可作为 ApplicationSet 之外的架构记录；下列字段是本文约定的决策数据，不是任一控制器 CRD 的内置字段：

{% raw %}
```yaml
cluster: "{{ .cluster.name }}"
transport: outbound-to-control-plane
writeOwner: workload-controller
stateFreshness: 5m
rotationOwner: platform-team
maxDeletePerWindow: 10
rollbackCondition: "fresh state unavailable or local reconcile fails"
```
{% endraw %}

## 动手实验

在两个 kind 集群中模拟 control-plane 与 workload。第一轮只从只读 ServiceAccount 读取，确认凭据不会写业务对象：

```bash
kubectl --context kind-workload auth can-i get deployments.apps --as=system:serviceaccount:gitops:reader -n demo
kubectl --context kind-workload get deploy -n demo -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.metadata.uid}{" "}{.metadata.resourceVersion}{"\n"}{end}'
```

第二轮让控制器管理单个 Deployment。记录 `git commit` 对应 revision、Application generation、live resourceVersion 和控制器时间。分别中断 Git、API、状态上报 15 分钟，恢复后验证三项：local desired 没丢、live object 无重复创建、`observed` 状态越过断链时间。

第三轮做 11 个可删除对象的金丝雀。先 dry-run selector，再把 `maxDeletePerWindow` 设为 10；第 11 个对象必须在下一窗口处理。随后轮换 agent/client 证书或 cluster credential：先新旧并存、小范围验证，再撤旧并证明旧凭据失败。任何步骤未能区分“请求超时”和“服务端已写入”，不得进入下一阶段。

### 上线检查清单

- **连接**：逐项验证 DNS、CA、服务器名、proxy、端口与发起方向；不把端口可通当身份可信。
- **状态**：期望 revision、本地 live、中央汇聚分别有时间戳与 max age；缓存 miss/重建不引发误删除。
- **凭据**：Git、registry、cluster、agent、FRP 各自最小权限；每类都有 owner、有效期、轮换与紧急吊销。
- **控制器**：ownership 唯一，队列、资源、重启、shard 变化有容量门槛；重启后能从 list/watch 重建状态。
- **删除**：count、selector、dry-run、canary、窗口限额、最终确认和恢复对象齐全；finalizer 阻塞不可粗暴移除。
- **SLO/runbook**：render、compare、sync、断链恢复、凭据轮换分别计时；告警链接到只针对该失败层的操作步骤。

## 常见误区与排障

| 误区 | 应要求的证据 |
| --- | --- |
| “端口通了，因此 GitOps 已可用” | TLS 身份、Kubernetes auth、Git/registry、live reconcile 四类结果 |
| “中央 Healthy，因此边缘状态新鲜” | workload live 读取时间、generation 与上报时间 |
| “Agent pull 消除了边缘组件” | 本地 controller、repo/credential、升级与缓存清单 |
| “vCluster 默认是硬多租户隔离” | worker node 模型、网络/存储边界与威胁模型 |
| “删除失败可直接重试” | UID/live 状态、finalizer、请求幂等性和服务端结果 |

## 自测题

<details markdown="1"><summary>1. 为什么断开 control-plane 后仍可能成功 reconcile？谁提供期望配置？</summary>
答案：本地控制器与已缓存或可重新获取的期望配置必须仍可用；缓存不能被当作无限期权威。</details>

<details markdown="1"><summary>2. 状态汇聚落后时，应先相信中央还是 workload API？</summary>
答案：Kubernetes live API 是 live truth，中央汇聚需带观测时间；先验证 API 再决定是否补偿。</details>

<details markdown="1"><summary>3. FRP、vCluster 和 Argo CD Agent 能否互相替代？</summary>
答案：不能。它们分别处理传输、控制面/API 隔离和 GitOps 调和信任边界。</details>

<details markdown="1"><summary>4. 批量删除如何缩小 blast radius？</summary>
答案：唯一 owner、精确 selector、dry-run、count 上限、分窗 canary、可恢复数据与最终确认共同生效。</details>

## 延伸阅读与参考资料

- [Kubernetes API Concepts：list/watch 与 resourceVersion](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes)
- [Kubernetes ServiceAccount TokenRequest](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)
- [Argo CD Declarative Setup：cluster credentials](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#clusters)
- [Argo CD High Availability](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
- [Argo CD Controller Sharding](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/#application-controller)
- [Argo CD Agent Architectural Overview](https://argocd-agent.readthedocs.io/latest/concepts/architecture/)
- [vCluster：What is vCluster?](https://www.vcluster.com/docs/vcluster/overview/what-is-vcluster)
- [FRP Authentication](https://gofrp.org/en/docs/features/common/authentication/)

上述资料用于确认连接方向、组件位置、认证和隔离语义；本文不据此宣称某两个未固定版本必然兼容。生产上线前仍应以锁定版本完成镜像、CRD、升级、负载、断链、轮换和删除演练。

## 下一篇预告

本系列正文到此结束；下一步按本文的迁移与验收清单固化版本、证据、回滚窗口和运行 runbook。
