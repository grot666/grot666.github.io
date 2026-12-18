---
layout: post
title: "Argo CD 从会用到懂原理 · 第8篇：工程决策框架"
date: 2026-12-26
author: yucheng YAN
tags: ["argocd-internals", "Argo CD", "architecture", "Agent", "edge"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 8
description: "不从拓扑名称选型；先固定部署信任、断网、凭据、缓存、重试与故障域，再比较集中式 push、Agent pull 和局部隔离。"
---

## 学习目标

- 用决策树而不是“分布式更先进”选择集中式 push 或 Agent pull。
- 对部署信任、Git/集群凭据、缓存真相、重试和 blast radius 分别验收。
- 识别 Agent 版本线与 Argo CD v3.5.x 的版本差异，不跨版本抄结论。
- 写出可复现的通用验证计划，并正确放置 vCluster、FRP 和 TLS。

## 前置知识

前七篇的组件与状态机是本文唯一预设。文中“push”指控制面持有目标 API 连接并由中央 controller 调和；“pull”专指已核对的 Argo CD Agent 连接模型，不泛指所有 GitOps。能力证据固定到 Argo CD v3.5.0 和 Agent v0.11.1；后者不是 v3.5.x 的兼容承诺。WSL/kind 实验基线为 Kubernetes 1.36–1.37。

## 引子

“边缘网络不稳定，所以一定上 Agent”遗漏了 Git、镜像、凭据和本地缓存：“控制面下线”与“仓库不可达”是两次故障。“集中式运维更简单，所以一定 push”也遗漏了目标 API 是否能被访问、中央凭据泄露后的影响面。可靠的顺序是先列出失败域和权威数据，再谈组件。

## 正文

### 决策对象不是图，而是六个不可合并的问题

| 维度 | 集中式 push | Agent pull（v0.11.1 已验证范围） | 验证问题 |
|---|---|---|---|
| 连接方向 | 控制面访问各目标 API | workload agent 主动连接 principal | 谁允许入站，断开多久 |
| 执行位置 | 中央 application-controller 调和目标 | workload 运行最小 Argo CD 组件、本地 reconcile | 断开后是否还能执行既有配置 |
| 凭据 | 中央保存目标集群 bearer/TLS 等凭据 | 目标无需把 Kubernetes 管理凭据交给中央；需管理 agent/client 证书与 Git/镜像凭据 | 谁能读 Secret，轮换多久 |
| 状态真相 | cluster API 为 live truth，Redis 可重建 | workload 的本地 Argo CD cache 为执行视图，principal 汇聚状态 | 状态旧了如何显示，链路恢复如何补偿 |
| 扩展 | 扩容 controller、repo-server；按 cluster shard | 每个 spoke 独立扩容/故障隔离，也增加部署与升级面 | 单实例最大应用/资源数、p95 reconcile |
| blast radius | 权限或配置失误可能影响所有授权 cluster | agent/principal 或单 spoke 仍是故障边界；中央证书/策略仍可能跨 spoke | 吊销一份凭据影响多少目标 |

Agent v0.11.1 文档确认两种模式：managed 由 control plane 向 workload 同步配置；autonomous 由 workload 向 control plane 汇报配置方向。它们共享“agent 向 principal 建立连接”的物理方向，但不共享配置权威。当前支持的完整集成要求每个 workload 至少运行 application-controller、repo-server 和 Redis；旧的“中央共享 repo-server/Redis”集成文档标为不再支持。不要把“中央只看界面”误写成远端没有控制器和缓存。

```mermaid
flowchart TD
  A[目标 API 可从控制面受限、可靠访问吗] -->|是| B{中央故障域可接受吗}
  A -->|否| C[优先验证 agent pull 或本地控制面]
  B -->|是| D[集中式 push；最小化 cluster Secret 权限]
  B -->|否| E[拆 Argo CD 实例或验证 Agent]
  C --> F{断链时仍需 GitOps
  还是只需保留现状}
  F -->|仍需| G[managed/autonomous 与本地 Git、镜像可达性测试]
  F -->|保留| H[冻结变更，确认状态陈旧标记]
```

版本必须单列。Agent 当前 tag v0.11.1 是 0.x；其文档仍说明项目处于 active development，不应把“稳定核心架构”写成 1.0 兼容或 GA 承诺。其 `go.mod` 固定了 Argo CD `v3.6.3` 依赖，而本文前序基线是 Argo CD v3.5.0。这个事实只说明“文档和机制按各自版本核对”，**不能推导 v0.11.1 与 v3.5.x 支持兼容**。生产选型必须在目标 Agent tag 的兼容说明、镜像、CRD 和升级路径上建立一条可执行矩阵；兼容性未验证的版本不能因次版本号相近而搭配。

### 信任边界与三种 truth

Git 是期望配置的权威，Kubernetes API 是 live resource 的权威，Redis/本地内存只是加速后的 cache。Agent principal 中汇聚的状态是带延迟的观测，不能抢先于 workload API 的本地权威。排障顺序应是：目标 API 可达且凭据可授权 → repo-server 输出是否一致 → controller 是否完成 compare/sync → cache/观测是否同步上报。

集中式 push 的首要信任边界是 cluster Secret：中央被攻破，所有其能访问的集群都在 blast radius 内。限制 destination、namespace、resource kind，独立 rotation，避免万能 kubeconfig。Agent pull 移除了中央到 workload API 的长期入站要求，却没有消除信任：principal 证书、agent 身份、Git 凭据和镜像凭据仍需最小权限；workload 本地 Argo CD 也要做 RBAC、审计和资源配额。

网络重试不代表事务成功。Kubernetes 写请求超时后只能比较 resourceVersion、status 和 live object 后决定是否重试；Application `retry` 适用于 sync attempts，不消除 Git/registry/API 的不同幂等性。验证时必须覆盖“请求已写入但客户端收到超时”，否则会把 at-least-once 错当永久失败。断链下允许哪一层继续调和、哪一层只保持缓存，应该写进 SLO，而不是由用户界面猜测。

### 可选隔离与传输组件

vCluster 可以作为**可选控制面隔离例子**：先证明租户确实需要独立 Kubernetes API、RBAC/CRD 生命周期，再决定 shared 或 private workers；它不是自动提升为硬多租户，也不等于 Agent 节点。FRP 同样只是可选的网络可达性/反向隧道例子，不是部署状态系统。FRP 官方文档已核对 token/OIDC 客户端认证，但其隧道认证不能替代 Kubernetes、Git 或 Agent 的身份。

TLS 必须分别验证 API server、Agent principal 和可选隧道：端点、服务器名、CA、证书轮换和代理各自不同。若只是“端口 443 已通”，仍可能在证书名、mTLS 或 HTTP/1.1 代理链上失败。不要把 vCluster + FRP 写成默认项目拓扑；只有现有网络和隔离需求通过验证后才引入。

工程决策表还应写进组织约束。谁负责证书轮换、谁能读取 cluster Secret、边缘节点是否能稳定访问 Git 和镜像仓库、是否允许 workload 集群保存敏感仓库凭据，都会改变“可运维”结论。一个拓扑在网络图上更短，不代表事件响应更短；若每个 spoke 都各自升级、备份和告警，平台团队必须预算相应人力。反之，中央 push 把故障收敛后，也会收敛权限和配置错误，不能用 HA 解决信任半径。

最终决策应该记录拒绝条件和退出路径：例如“控制面不能连入目标 API”是 Agent 候选的必要条件，但不是充分条件；“Agent 断链后本地应用继续调和”必须经过注入测试；“vCluster 隔离可信”必须说明共享节点是否符合业务威胁模型。若连续升级两个版本都要求停机、状态迁移不可逆或证书撤销需手工访问每站点，就应回退到更简单的控制面拆分，而不是继续增加传输层补丁。

还要区分可用性目标与一致性目标。“中央看不到状态”未必代表 workload 停止；“local sync 成功”也未必已上报中央。设计时为 Application generation、repo render、local reconcile、status report 分别定义计时器和最大落后；恢复时先补齐最终状态，不要求旧事件逐条回放。若运维仍只检查一个绿色图标，就无法知道绿色来自新鲜 API 读取、旧 Redis 快照，还是断链前的最后汇报。

选型评审至少留下五份证据：一份网络方向图、一份凭据清单、一份权限与 blast radius 测试、一份断链恢复时序、一份升级回滚记录。每项证据必须注明采样时间和版本，不能用另一环境的截图替代。这样当规模、网络或组织边界变化时，可以只重跑受影响的验证，而不必重新相信一张不可追溯的架构图。

## 动手实验

本实验只验证决策前提，不声称证明 Agent 与 v3.5.x 兼容。WSL 需可运行 kind，两个集群模拟控制面与 workload 的不同 API/凭据边界。

```bash
set -euo pipefail
KIND_NODE_IMAGE=${KIND_NODE_IMAGE:-kindest/node:v1.36.0}
kind create cluster --name cd-decision-hub --image "$KIND_NODE_IMAGE"
kind create cluster --name cd-decision-edge --image "$KIND_NODE_IMAGE"
# 若验证 1.37 基线，启动前设置 KIND_NODE_IMAGE=kindest/node:v1.37.0。
kind get kubeconfig --name cd-decision-edge > edge-kubeconfig
kubectl --context kind-cd-decision-edge create ns decision-workload
kubectl --context kind-cd-decision-edge create sa local-reconciler -n decision-workload
cat > local-reader.yaml <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: local-reader, namespace: decision-workload}
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: local-reader, namespace: decision-workload}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: local-reader}
subjects: [{kind: ServiceAccount, name: local-reconciler, namespace: decision-workload}]
EOF
kubectl --context kind-cd-decision-edge apply -f local-reader.yaml
kubectl --context kind-cd-decision-edge auth can-i list deployments -n decision-workload --as system:serviceaccount:decision-workload:local-reconciler
kubectl --context kind-cd-decision-edge auth can-i create secrets -n decision-workload --as system:serviceaccount:decision-workload:local-reconciler
KUBECONFIG=edge-kubeconfig kubectl get ns --request-timeout=5s
kubectl --context kind-cd-decision-hub get ns --request-timeout=5s
```

预期前三行关键结果分别为已创建对象、`yes` 和 `no`。接着停止 Docker 中 edge 集群的控制节点只会测试控制面不可达假设；本实验不执行破坏性停止。真实 Agent 候选还必须增加四项：network outage 后工作负载继续/暂停的观测；恢复后配置与状态补发；证书吊销；中心 principal 故障下 Git/镜像改动结果。

清理文件和两个集群：

```bash
rm -f edge-kubeconfig local-reader.yaml
kind delete cluster --name cd-decision-edge
kind delete cluster --name cd-decision-hub
```

预期每次删除都显示 `Deleting cluster` 及 `Cluster deleted`（无需保留输出文件）。

## 常见误区与排障

| 现象 | 先验证 | 处理原则 |
|---|---|---|
| 端口可通但无法操作 | `auth can-i` 的具体 verb/resource/namespace | 分开诊断网络、TLS 身份和 Kubernetes 授权 |
| 中央状态看似过时 | 目标 API 的 uid、resourceVersion、generation | live truth 优先；cache/汇聚状态必须带观测时间 |
| Agent 后仍需中央部署组件 | 每个 spoke 上 controller、repo-server、Redis | v0.11.1 所支持集成不是“零本地组件” |
| 超时后重复创建 | 请求前后 live object 与操作日志 | 先确认服务端是否已执行，再决定是否安全重试 |
| vCluster/FRP 被当成默认 | 它们解决的具体隔离或网络问题 | 只有边界和回滚都写清，才作为可选组件 |

### 通用验证计划

1. 固定版本与镜像 digest，记录兼容矩阵和 CRD diff。
2. 对每条链路分别注入 DNS、证书、auth、Git、registry、API 超时。
3. 在 1/10/100 应用与 1/10/100 集群规模测 render、compare p95、队列深度和 watch 事件数。
4. 断链 15 分钟，恢复后核对 desired revision、resourceVersion、OutOfSync/Unknown 恢复时间。
5. 撤销一份 workload/Agent 凭据，证明其他 spoke 不受影响；再做整控制面重建。
6. 每次失败均记录回滚条件、数据面状态和人工恢复步骤。

## 自测题

<details markdown="1">
<summary>1. Agent v0.11.1 与 Argo CD v3.5.x 是否可直接搭配？</summary>
答案：仅凭已读资料不能。v0.11.1 的 go.mod 使用 Argo CD v3.6.3，必须先验证目标 Agent/Argo 组合。</details>

<details markdown="1">
<summary>2. 中央 principal 缓存显示 Healthy 是否证明 workload API 当前 Healthy？</summary>
答案：不是。需检查观测时间、连接状态并回读 workload live state。</details>

<details markdown="1">
<summary>3. 请求超时后为什么不能无条件重试创建？</summary>
答案：服务端可能已执行；先用稳定身份查询 live object 和 resourceVersion，避免把成功请求当失败。</details>

<details markdown="1">
<summary>4. FRP token 能否替代 Kubernetes ServiceAccount token？</summary>
答案：不能。它只认证隧道参与方，不授予 Kubernetes API 权限。</details>

## 延伸阅读与参考资料

已打开并使用的官方资料：

- [Argo CD v3.5.0 High Availability](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/high_availability.md)
- [Argo CD v3.5.0 动态集群分布](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/dynamic-cluster-distribution.md)
- [Argo CD v3.5.0 Resource tracking](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/resource_tracking.md)
- [Agent v0.11.1 架构](https://github.com/argoproj-labs/argocd-agent/blob/v0.11.1/docs/concepts/architecture.md)
- [Agent v0.11.1 模式](https://github.com/argoproj-labs/argocd-agent/blob/v0.11.1/docs/concepts/agent-modes.md)
- [Agent v0.11.1 Argo CD 集成](https://github.com/argoproj-labs/argocd-agent/blob/v0.11.1/docs/concepts/argocd-integration.md)
- [Agent v0.11.1 同步协议](https://github.com/argoproj-labs/argocd-agent/blob/v0.11.1/docs/concepts/sync-protocol.md)
- [Agent v0.11.1 `go.mod`](https://github.com/argoproj-labs/argocd-agent/blob/v0.11.1/go.mod)
- [vCluster 隔离起点](https://www.vcluster.com/docs/vcluster/)
- [FRP Authentication](https://gofrp.org/en/docs/features/common/authentication/)

未验证项：本文未声称 Agent v0.11.1 可运行于 Argo CD v3.5.x，未验证具体 scale 上限、FRP 各版本 TLS 配置、任一 vCluster 共享节点模型的硬租户安全属性；涉及生产前必须按选定版本补做兼容、负载和故障注入。

## 下一篇预告

本系列至此结束。接下来应把这份决策框架变成你自己环境的架构记录：列出信任边界、故障演练、版本兼容矩阵和升级/回滚证据，而不是再增加一个“推荐拓扑”。
