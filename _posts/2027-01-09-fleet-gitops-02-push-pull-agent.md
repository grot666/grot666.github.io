---
layout: post
title: "Fleet 规模的 GitOps——边缘集群与控制面工程 · 第2篇：Push、Pull 与 Agent 的数据面"
date: 2027-01-09
author: yucheng YAN
tags: ["fleet-gitops", "Argo CD", "argocd-agent", "push", "pull", "edge"]
series: "fleet-gitops"
series_title: "Fleet 规模的 GitOps——边缘集群与控制面工程"
series_order: 2
description: "以 Argo CD v3.5.x 和 argocd-agent v0.11.1 的固定证据比较网络、凭据、状态传输、调谐位置与断线恢复。"
---

## 学习目标

完成本文后，你应能：

- 在一张图中标出 push 与 pull 的连接发起者、业务连接方向和状态方向，而不把三者混成一支箭头。
- 对凭据、desired/live state、cache、reconcile 位置分别指定存放和权威位置。
- 用 Argo CD Agent v0.11.1 已验证的 gRPC/CloudEvents、managed/autonomous 与 resync 机制描述恢复，避开“自动永远不丢数据”的承诺。
- 设计断链实验，记录控制面视图 age、目标 live state 和本地 reconcile 是否继续，分别判定三项结果。
- 固定版本做一次源码与文档核验，并证明本文没有使用 main/master 的可变结论。

## 前置知识

需要先读懂 Application 的 desired/live/status、cluster Secret、ApplicationSet 和 Kubernetes list/watch。Push 基线是 **Argo CD v3.5.x**；源码例证固定为 **v3.5.0**。Agent 基线只固定为 **argocd-agent v0.11.1**，它明确处于 active development，不是 Argo CD v3.5.x 的自动兼容承诺。其固定 `go.mod` 使用 Argo CD v3.6.3，因此不得由 Agent 版本号推导出可与 v3.5.x 生产组合；真实部署要建立各自镜像、CRD、升级和回滚矩阵。

本文只陈述 v0.11.1 官方文档已描述且其固定 tag 内可核对的能力。很多 Agent 文档也会随实现快速变化，运行前必须保存 tag、镜像 digest 与所选模式。Kubernetes 目标实验范围是 1.36/1.37；这只限定实验基线，不代替 Argo CD/Agent 的兼容矩阵。

## 引子

“push”与“pull”常被画成网络箭头，随后错误地推出安全和可用性结论。应拆为五个问题：谁主动建立连接？控制面保存谁的凭据？传输的是 desired、status 还是 Kubernetes API 请求？哪一台 controller 执行 reconcile？链路断开后，哪层仍能工作、恢复时怎样补洞？

本文的 **push** 指中央 application-controller 使用目标 cluster Secret 连接目标 Kubernetes API；**Agent pull** 指 workload 的 Agent 主动连 principal，目标本地运行已验证所需的 Argo CD 组件。Git pull 与 FRP 端口转发都不是这个分类。

## 正文

### 1. 网络方向：连接发起方向不等于所有数据方向

Argo CD push 中，控制面 application-controller 需要连接每个目标 API，读取 live、watch 对象并在同步时写入。cluster Secret 的 `server/config` 是连接输入；v3.5 官方声明式配置与固定 [`util/db/cluster.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/db/cluster.go) 可核对。

Agent v0.11.1 反过来：Agent 位于 workload，连接只由它发起至 principal。连接建立后使用双向 gRPC stream，并可承载两端事件；“双向数据”不表示 principal 主动建立一条入站连接。[固定 tag architecture](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/architecture.md)。

```mermaid
flowchart LR
  subgraph Push
    C1[中央 controller] -->|中央发起，watch/read/write| K1[目标 Kubernetes API]
    K1 -->|live/status 请求响应| C1
  end
  subgraph AgentPull
    A2[workload Agent] -->|Agent 发起 gRPC stream| P2[principal]
    P2 <-->|双向事件与控制消息| A2
    AC2[目标本地 application-controller] -->|本地 API 连接| K2[目标 Kubernetes API]
  end
```

因此 push 的网络门槛是中央到每个 API 的路由、TLS 与权限；Agent 的门槛则是每个 Agent 到 principal 的出站 TLS，另加 workload 到 Git、镜像仓库和本地 API 的可达性。

### 2. 凭据边界：中央不收 cluster token，不等于没有敏感面

Push 下，中央持有或生成访问目标 API 的 bearer token/TLS 参数，cluster Secret 能读取的人会改变 blast radius。降低权限、拆分 AppProject 与定期轮换可以缩小影响，但无法消除集中授权这一事实。

Agent v0.11.1 文档描述 principal/agent 的 mTLS，并允许 Agent 客户端证书识别到 principal。固定 [sync protocol](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/sync-protocol.md) 还说明连接生命周期包含 authentication/authorization、队列和 resync。中央不需要保存目标 Kubernetes 管理凭据，不表示中央无信任：principal 身份、Agent 私钥、Git/仓库 Secret、镜像凭据和本地 Argo CD RBAC 仍需分别保护。

必须区分：Agent 连接证书只能授权 principal 与 Agent 交换消息；它不能自动成为目标 API 的 workload identity。应用调谐仍由目标本地 Argo CD 进程使用其 Kubernetes 权限执行。撤销 Agent 证书，验证的是控制信道失效，不应替代测试目标 controller 的 ServiceAccount 权限。

### 3. 状态运输与 reconcile 位置

Push 中，目标 API 是 live 权威，中央 controller 的 cache 是可重建观察。官方 v3.5 [HA 文档](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/high_availability/) 明确 Redis 只是 disposable cache，权威数据仍是 Kubernetes 对象。

Agent v0.11.1 的完整集成文档要求 workload 至少运行 application-controller、repo-server 和 Redis；前序“中央共享 repo-server/Redis”集成在该 tag 中标为不再支持。[固定 integration doc](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/argocd-integration.md)。reconcile 因此发生在 workload，不是 principal 收到 event 后代写目标 API。

模式决定配置权威：

| 模式 | 配置流向 | 状态流向 | 中央可做的已验证操作 |
|---|---|---|---|
| managed | principal → Agent → 本地 Argo CD | Agent status → principal | 管理 spec、删除、触发同步等 |
| autonomous | workload 本地配置 → Agent → principal | 本地状态随配置同步回中央 | 观察；文档还允许转发 sync/terminate |

固定 [Agent modes](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/agent-modes.md) 与 [managed](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/user-guide/managed-agent/index.md)、[autonomous mode](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/user-guide/autonomous-agent/index.md) 是本文边界。可同步的不是“整个集群状态”的任意快照，而是文档列出的 Application/AppProject 等 Argo CD 配置与 status/resource 事件；不要据此声称 Agent 是通用数据库复制产品。

### 4. 断线、缓存与恢复必须分层验收

Push 中控制面到 API 中断时，中央 controller 无法获得新 live truth；旧 Redis/内存快照不能冒充最新状态。恢复网络后，它依靠 Kubernetes list/watch、比较和重试重新收敛，而不是由 cache 单独决定世界。

Agent 的固定架构文档明确假设连接不永远可用：若配置正确，workload 的本地 reconcile 可在 principal 断开时继续。它同时提醒，若 workload 依赖控制面的 repo-server 或 Redis，则仍存在控制面依赖；v0.11.1 integration doc 因此只支持完整本地组件模式。断线仍不自动补齐 Git/registry/API 可达性，本地 controller 能运行，不表示它能拉新 revision 或新镜像。

v0.11.1 sync protocol 使用 checksum/resource inventory 触发 resync，并描述 Agent 自动重连、pending event 与 at-least-once/idempotent 处理。不要把“队列在短断线保留”写成持久消息总线保证；协议文档的队列生命周期说明它们在连接期间创建，断开时清理。真正恢复的可验证证据是重连后 inventory/checksum、缺失资源补偿、最终 desired 与 live 收敛一致。

一个可靠的 SLO 至少分四项：中央看见状态的最大 age、目标本地完成一次 reconcile 的时延、控制信道重连时延、恢复后状态一致性。任一一项达标都不能替代其他三项。

### 5. 选择结论：不要用 Agent 掩盖共同依赖

满足“控制面不应入站访问目标 API”、成员经常位于 NAT/防火墙后，才是 Agent 候选的必要条件；还要验证每个 workload 可承担 controller/repo-server/Redis、Git 和镜像可达、证书轮换与升级。集中式 push 则保留单一组件集合、中心缓存与更少边缘进程，代价是集中凭据、连接与故障域。

也不要宣称一个实现天然跨信任区。Agent 主配置方向在 managed 模式仍由 central policy 决定；autonomous workload 失控仍可能污染中央观测。应以 AppProject、命名空间、Agent mapping、证书授权和审计日志组合治理。离线站点若长期无法访问 Git 或 registry，应采用受控镜像/缓存策略，而不是把“断开 principal”错误地等同于“完全 air-gap 自给”。

### 6. 一次断链恢复应按时序取证

故障演练不应只拔网线后查看中央图标。先固定三个基线：目标 API 中已运行对象的 UID、resourceVersion 与镜像；workload 本地 Application 的 resolved revision、status 和 controller 日志；principal 上最近一次收到的状态时间。然后切断 Agent 到 principal 的连接，分别记录 Git revision 是否变化、workload 是否仍能比较、已有工作负载是否健康，以及中央状态 age 如何增长。

如果 managed 模式的控制配置只在 principal 新增，断链期间 workload 不可能凭空知道该变更；恢复后才应由事件或 resync 补齐。若 autonomous 模式在 workload 本地通过 Git 提交新配置，目标本地可能继续渲染和同步，但 principal 仍只显示旧观测。两个结果都不构成数据丢失，应区分“执行是否发生”与“中央何时知晓”。

恢复时先看 transport，再看资源一致性。第一阶段确认 Agent 重连、证书授权和 stream 建立；第二阶段读取 resync 的 resource list/checksum 差异；第三阶段确认 Application/AppProject 等 resource identity；第四阶段对照 resolved revision 与目标 live resource。只要前一阶段失败，就不要通过强制改 status 或删除缓存掩盖。若 checksum 相同但 live 资源不同，说明 Agent 配置运输与 workload reconcile 是两条状态轴，必须转向目标 controller、Git、admission 或权限。

冲突处理也要在演练前定义。managed 模式里，本地非授权修改配置应服从 principal；autonomous 模式里，中央无法把不同 spec 当作领导副本写回。固定 v0.11.1 的 source UID、Application 复现和重建策略可决定事件缺失后的对象身份，但它们不是冲突合并算法。删除并重建同名 Application 时，必须观察 UID、finalizer 和实际工作负载，避免把 status 补齐误当作业务资源回滚。

验收报告最终至少给三张时间表：控制信道从失败到重连、配置从源端到受管端、目标对象从旧 revision 到新 revision。任意一张缺失，都不能写成“恢复完成”。还应记录重复事件产生的重复操作是否最终幂等，事件 at-least-once 不等于 Kubernetes 写操作每次副作用完全相同，只有依据资源状态和操作语义决定重试，才能证明恢复不是偶然成功。

## 动手实验

以下实验不依赖真实 Agent 服务；它固定克隆 v0.11.1 和 Argo CD v3.5.0，生成不可变证据，并用 KIND 命名两个 Kubernetes 1.36/1.37 基线。只做方向与文件核验，不假装完成 Agent 生产验收。

```bash
export LAB=fleet-transport-lab
mkdir -p "$LAB" && cd "$LAB"
git clone -q --depth 1 --branch v3.5.0 \
  https://github.com/argoproj/argo-cd.git argo-cd-v3.5.0
git clone -q --depth 1 --branch v0.11.1 \
  https://github.com/argoproj-labs/argocd-agent.git agent-v0.11.1
printf '%s\n' 'Argo CD:' "$(git -C argo-cd-v3.5.0 describe --tags --exact-match)"
printf '%s\n' 'Agent:' "$(git -C agent-v0.11.1 describe --tags --exact-match)"
grep -n 'agent.*initiat\|initiating component' agent-v0.11.1/docs/concepts/architecture.md
grep -n 'resync\|checksum\|At-least-once' agent-v0.11.1/docs/concepts/sync-protocol.md | head -20
grep -n 'application-controller.*repo-server.*redis' \
  agent-v0.11.1/docs/concepts/argocd-integration.md
grep 'github.com/argoproj/argo-cd/v3 ' agent-v0.11.1/go.mod
if command -v kind >/dev/null && command -v docker >/dev/null; then
  kind create cluster --name fleet-control --image kindest/node:v1.36.4
  kind create cluster --name fleet-workload --image kindest/node:v1.37.0
  kubectl config get-contexts
fi
```

### 预期结果

两个 `describe` 必须分别输出 `v3.5.0` 与 `v0.11.1`；grep 必须找到 Agent 主动发起连接、resync/checksum、完整本地 Argo CD 组件的说明；`go.mod` 应显示 `v3.6.3` 依赖，证明不能直接宣称 v3.5.x 兼容。若安装了 kind/Docker，两个 context 应出现且不需要 port-forward 或对外 TLS。该实验只验证版本证据与集群基线；不运行的条件不会被伪装成 Agent 功能通过。

### 清理

```bash
kind delete cluster --name fleet-control 2>/dev/null || true
kind delete cluster --name fleet-workload 2>/dev/null || true
cd .. && rm -rf "$LAB"
```

## 常见误区与排障

| 现象 | push 首查 | Agent pull 首查 |
|---|---|---|
| 中央无法看到最新状态 | 目标 API 路由/TLS、cluster Secret、watch 权限 | principal-Agent 连接、mTLS、事件/resync 日志 |
| 本地工作负载未变 | repo-server render、controller cache、sync 权限 | workload controller 日志、Git/registry、本地 Redis/API |
| 断线期间绿色未变 | 比较 `reconciledAt` 与 status age | 中央仅是最后上报；检查 workload 本地真实状态 |
| 恢复后仍缺 Application | 触发 refresh，检查 desired 与 live identity | inventory/checksum 是否对齐、source UID/mode |
| 身份认证失败 | token/CA 与目标 RBAC | Agent client cert/principal 授权，与 workload RBAC 分开看 |

## 自测题

<details markdown="1"><summary>1. Agent 的双向 stream 为什么仍叫 pull？</summary>Agent 是连接发起者；stream 建立后 principal 与 Agent 都可发消息，但不代表 principal 主动入站连接 workload。</details>
<details markdown="1"><summary>2. principal 不保存 cluster token 就安全吗？</summary>不是。仍要管理 Agent 证书、principal、Git/镜像 Secret、本地 RBAC 和中央配置写权限。</details>
<details markdown="1"><summary>3. 断开 principal 后一定能继续部署吗？</summary>只在 workload 本地组件、Git、镜像和已需状态可用时才可能；需按 managed/autonomous 的配置来源分别验证。</details>
<details markdown="1"><summary>4. resync 的证据是什么？</summary>重连后 inventory/checksum、缺失资源补齐、source UID 与最终 status 一致；不是只看到“connected”。</details>
<details markdown="1"><summary>5. v0.11.1 可直接搭配 Argo CD v3.5.x 吗？</summary>不能直接结论。固定 tag 依赖 v3.6.3，需通过目标版本兼容、升级和回滚矩阵验证。</details>

## 延伸阅读与参考资料

- [Argo CD v3.5 Architecture](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/architecture/) — controller、repo-server 与目标 API 数据路径。
- [Argo CD v3.5 Declarative Setup](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/#clusters) — cluster Secret 与目标连接。
- [Argo CD v3.5 High Availability](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/high_availability/) — Redis 为可重建 cache。
- [argocd-agent v0.11.1 Architecture](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/architecture.md) — Agent 发起连接、本地自治。
- [argocd-agent v0.11.1 Integration](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/argocd-integration.md) — workload 本地 application-controller/repo-server/Redis。
- [argocd-agent v0.11.1 Sync Protocol](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/concepts/sync-protocol.md) — CloudEvents、checksum、resync 与重连语义。
- [argocd-agent v0.11.1 Features](https://raw.githubusercontent.com/argoproj-labs/argocd-agent/v0.11.1/docs/features/index.md) — 已说明的能力、模式与限制。

## 下一篇预告

下一篇将以 fleet 上的发布波次、暂停开关、回滚与证据账本为对象，把“批次小、状态新鲜、影响可逆”落实为控制面运行流程。
