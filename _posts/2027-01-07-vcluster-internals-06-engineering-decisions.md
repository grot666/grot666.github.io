---
layout: post
title: "vCluster 内部原理 · 第6篇：工程决策、故障域与平台责任"
date: 2027-01-07
author: yucheng YAN
tags: ["vcluster-internals", "vCluster", "Kubernetes", "architecture", "platform-engineering"]
series: "vcluster-internals"
series_title: "vCluster 内部原理"
series_order: 6
description: "用信任、租户、运营和故障域选择 namespace、vCluster 或独立集群，并形成升级、备份、凭据轮换与灰度清单。"
---

## 学习目标

- 用 namespace、共享节点 vCluster、私有节点 vCluster 和独立集群的“获得/付出”比较选型。
- 区分控制面隔离、硬件信任、API 生命周期、运维面与故障传播。
- 设计开发、CI、边缘控制面的不同生命周期与失败语义。
- 将升级、备份、恢复、凭据轮换及容量变化落实成平台责任。
- 使用决策树和滚动门槛做可回退上线。

## 前置知识

本文是系列收尾，假设前五篇已说明 API、同步、名称转换和多租户边界。系列基线是 **vCluster v0.38.0**；截至 2026-12-18 已核验 GitHub 最新稳定 release 为 **v0.38.1**。两者均处 0.38 系列，但本文不把 patch 版本自动当成无需回归；升级前仍需固定镜像 digest、Kubernetes 版本和 `vcluster.yaml`。本文把 Argo CD 与 FRP 仅作为可选部署或网络例子，不依赖任何项目拓扑。

## 引子

“每个团队一个集群”可能是控制面过度复制，“所有人一个 namespace”也可能把 CRD、RBAC 和配额压成一条争议边界。选型不是寻找口号，而是把需求拆成控制面多样性、工作负载可信度、节点专属性、断链能力和运维预算。vCluster 的价值是给租户独立 Kubernetes API 和控制面体验，同时复用宿主；其代价是同步、映射、宿主 admission 和额外控制面的运行责任。

## 正文

### 三个对象与六个判断

namespace 的租户共享 API、apiserver 版本、CRD 和准入；vCluster 共享节点时租户有独立 API/RBAC/CRD，但 Pod 最终仍被宿主节点执行；独立集群拥有自己的控制面、节点、网络和存储故障域。真正选择时先问：

1. 租户是否需要不同 Kubernetes 版本、CRD 生命周期或 cluster-admin 体验？
2. 用户能否提交任意镜像/容器行为，是否属于不可信或外部租户？
3. 是否需要共享节点节省成本，或必须通过专用机器降低内核/硬件 blast radius？
4. 控制面故障能否只影响一个租户，或必须完全不依赖中央宿主？
5. 平台能否承担控制面数量、证书、备份、升级、观测与配额？
6. 退出路径是什么：导出对象、重建连接、迁移持久卷或保留只读副本？

### 信任、租约与运营矩阵

| 维度 | namespace | 共享节点 vCluster | 独立集群 |
|---|---|---|---|
| API/RBAC | 共享 Kubernetes API、cluster-scoped 资源和版本 | 独立虚拟 API、RBAC 与 CRD；对象按配置同步 | 全部独立 |
| 信任边界 | 适合受同一平台策略管理的高信任成员 | 适合可信内部团队；共享内核仍不是不可信 tenant 的硬边界 | 节点/运行时/控制面可物理或账户隔离 |
| 控制器/CRD | 共享版本与安装冲突 | 各租户可独立控制面体验，但宿主同步必须限定 | 生命周期独立，迁移和升级成本最高 |
| 故障传播 | API、控制面、节点故障通常共同影响 | 租户控制面可独立，宿主 API、CNI、节点仍共享 | 可切分为独立故障域，仍受共享网络/云账户影响 |
| 资源公平 | namespace quota、LimitRange、Priority | 宿主 namespace quota + 虚拟集群策略 + 节点隔离 | 集群配额、节点池及账户级限额 |
| 运营负担 | 最低 | 中；映射、同步、控制面、宿主两层观测 | 高；升级/备份/认证/库存全部复制 |

矩阵中不存在“安全总分”。共享节点 vCluster 给内部团队隔离 API 生命周期，但当租户能运行特权 Pod、操纵 host namespace 或利用内核漏洞时，独立 API 不能补偿。私有节点 vCluster 是第三个实际档位：复用控制面产品化，却给每个租户专用机器；其能力和组织订阅要求仍要按版本确认，不能只从“虚拟集群”名称推导。

```mermaid
flowchart TD
 A[需要独立 Kubernetes API/版本/CRD吗] -->|否| N[先用 namespace + 强 RBAC/Policy/Quota]
 A -->|是| B{租户是否可信且可受共享节点策略约束}
 B -->|否| C[独立集群或经验证的私有节点]
 B -->|是| D{需要长期统一平台还是一次性开发/CI}
 D -->|一次性| E[短生命周期 vCluster；自动到期与清理]
 D -->|长期| F[评估 vCluster 控制面 SLO、升级与备份成本]
 F --> G{宿主故障是否超过租户容忍域}
 G -->|是| H[拆宿主/区域或使用独立集群]
 G -->|否| I[共享节点 vCluster；按容量和信任分片]
```

### Dev、CI 与边缘控制面

开发环境优先启动快、可重建和成本低。vCluster 可为开发者提供接近集群的 API，而不应保存唯一重要数据；短 TTL、定时删除、不可复用 kubeconfig 和镜像缓存比长备份窗口更重要。若开发者只需要 namespace 和部署权限，namespace 更简单，先不要制造独立控制面。

CI 需求是不可预测的 CRD/controller、自测和并发隔离。短生命周期 vCluster 可以避免不同构建共用 cluster-scoped 名称；若 CI 只创建普通 namespace 资源，共享 runner namespace 也许足够。设置总并发上限、按任务销毁、容量配额和最大 TTL；不要把“测试结束”消息当删除凭据，清理任务必须可重入并有失败告警。

边缘控制面的第一问是站点断链后谁还能调和。若边缘只保留工作负载，集中式 Argo CD push 需要控制面到 API 的连接；如果需要断链后继续 reconcile，本地控制面/Agent 候选还必须有本地 Git、镜像和凭据。vCluster 可隔离控制面，但不天然提供边缘自治。FRP 只可作为控制平面到达的可选网络手段，不改变 Kubernetes RBAC、证书和数据所有权。边缘至少应区分控制面健康、连接健康、资源 sync 和业务健康，不能用一个绿色探针覆盖。

### 故障域与平台责任

控制面分层画出 `租户 apiserver/etcd`、`syncer`、`宿主 apiserver/etcd`、`scheduler/CNI/CSI`、`节点/区域`。一个租户 API 故障只影响该租户；宿主 API 或 CNI 故障可能波及全部共享租户。HA 复制控制器也不能改变共同依赖。因此平台 SLO 应分别记录控制面创建成功率、API p99、sync 延迟、Pod 启动和数据卷恢复时间；容量仪表盘按每个租户和宿主整体双层展示。

责任模型必须明确 owner：平台负责支持矩阵、镜像供应、host admission、quota、网络策略、节点修复、备份工具和日志保留；租户负责应用 RBAC、依赖版本、资源请求和应用数据一致性。托管 vCluster 不意味着平台自动备份租户应用数据库，也不意味着租户可修改平台 admission。紧急 runbook 要说明谁能访问宿主 namespace，租户管理员能看何种日志，以及证据是否含 Secret。

### 升级、备份与凭据轮换

升级按“控制面→同步契约→工作负载”观察，不与 Kubernetes 大版本、CRD 大版本、CNI 和存储变更捆绑。先在同版本 kind/沙箱离线重建，再选 1 个金丝雀；逐项验证 API 发现、CRD、webhook、对象 UID/名称映射、SSA owner、Pod 启动、服务与卷。rollback 门槛必须在变更前写明，尤其同步资源一旦被双向修改，旧 chart 回退可能只恢复控制面，不自动恢复对象。

备份至少包含虚拟控制面 backing store、平台配置、CRD/schema、宿主级持久卷元数据和租户应用数据；必须进行恢复演练，而非只检查快照“完成”。控制面恢复后先比较对象数量、UID/命名映射和 generation，再允许 controller reconcile。不要把宿主 namespace 备份当作完整虚拟集群备份，也不要把应用 PVC 交给控制面快照工具猜测。

凭据轮换采用 overlap：先签发新管理员/租户凭据和新证书信任，单租户切换，验证 API/TLS、审计和吊销，再撤销旧凭据。Kubeconfig、CLI token、webhook client secret、controller ServiceAccount 和可选隧道 token 是不同身份，必须独立 owner 和到期时间。自动任务不能将新旧凭据同时写入日志或命令参数；若切换失败，先停灰度，恢复旧信任，最后再查同步和应用状态。

## 动手实验

实验仅用于一次性 kind，覆盖“从租户 API 看似独立、宿主仍有承载对象”。WSL 中执行：

```bash
set -eu
command -v docker kind kubectl curl sha256sum >/dev/null
LAB="$HOME/vcluster-capstone-06"
CLUSTER=vc-decision-06
mkdir -p "$LAB"
kind get clusters | grep -qx "$CLUSTER" && { echo 'cluster 已存在'; exit 1; }
kind create cluster --name "$CLUSTER" --wait 120s
V=v0.38.0
BASE="https://github.com/loft-sh/vcluster/releases/download/$V"
curl -fsSL "$BASE/vcluster-linux-amd64" -o "$LAB/vcluster"
curl -fsSL "$BASE/checksums.txt" -o "$LAB/checksums.txt"
(cd "$LAB"; grep ' vcluster-linux-amd64$' checksums.txt | sha256sum -c -)
chmod 700 "$LAB/vcluster"
"$LAB/vcluster" --version
```

固定版本的二进制创建共享节点租户；CLI 命令名称、输出和配置均属于该实验版本：

```bash
"$LAB/vcluster" create decision-demo --namespace tenant-demo
kubectl get ns
kubectl auth can-i create clusterrole
kubectl get nodes
kubectl create deployment demo --image=registry.k8s.io/pause:3.10 --replicas=1
kubectl get deploy,pod
"$LAB/vcluster" disconnect
kubectl config use-context kind-vc-decision-06
kubectl -n tenant-demo get pod,deployment,statefulset
```

预期租户能看到自己的 API namespace；未显式同步 Node 时 `kubectl get nodes` 可能为空。宿主 context 则看到带租户映射名称的承载 Pod/控制面对象。若租户 `clusterrole` 请求被拒绝或租户 API 不可见，分别检查连接 context、虚拟 RBAC与宿主 RBAC；不要把空 Node 误判为节点故障。

再做一个只读决策事实采集，禁止修改生产：

```bash
kubectl -n tenant-demo get resourcequota,networkpolicy -o wide
kubectl -n tenant-demo get pods -o json |
  jq '{items:(.items|length), namespaces:[.items[].metadata.namespace]|unique,
       hosts:[.items[].spec.nodeName]|unique}'
```

这组证据用于验证：控制面对象在哪个宿主 namespace、是否配置 quota/network policy、所有工作负载最终调度到哪些节点。它不能证明 host policy 已完整加固；还必须从实际 CNI、Pod Security 和 admission 审计补齐负面测试。整个实验清理由 kind 一次完成：

```bash
kind delete cluster --name "$CLUSTER"
rm -f "$LAB/vcluster" "$LAB/checksums.txt"
rmdir "$LAB" 2>/dev/null || true
unset LAB CLUSTER V BASE
```

## 常见误区与排障

| 误区 | 事实与下一步 |
|---|---|
| vCluster 是“廉价独立集群” | 先问独立控制面是否足够；共享节点仍共享内核、CNI、CSI 与宿主故障域 |
| namespace 已能满足，所以无需 CRD 规划 | 测试 cluster-scoped CRD 名冲突、版本升级和 cluster-admin 需求 |
| 独立 API 意味边缘可断网运行 | 分别验证镜像、Git、凭据、控制器和 API；控制面虚拟化不等于自治 |
| 备份了 YAML 就足够 | 恢复 backing store、schema、卷/数据库和映射关系；做真实恢复演练 |
| 升级只看 Pod Ready | 额外检查 CRD discovery、SSA、sync 延迟、webhook、调度和持久数据 |
| 新证书生效即可完成轮换 | 还要证明旧凭据被拒绝、审计连续、受影响范围正确和回滚路径可用 |

## 自测题

<details markdown="1">
<summary>1. 何时 namespace 比 vCluster 更好？</summary>

当租户不需要独立 Kubernetes 版本、CRD 生命周期或 cluster-level API，且共享 RBAC/策略足够时。
</details>

<details markdown="1">
<summary>2. 共享宿主上为何不能只按控制面副本计算 blast radius？</summary>

API、调度器、CNI、CSI、节点和存储仍可能是共同故障域；副本数量不消除共同依赖。
</details>

<details markdown="1">
<summary>3. 升级金丝雀应核对哪些“绿灯”之外的事实？</summary>

API discovery、CRD/webhook、managedFields、对象映射、sync 延迟、Pod/Service/Volume 行为及恢复点。
</details>

### 决策树与 rollout 清单

1. 写明租户可信度、数据级别和必须隔离的资源；未说明“不信任什么”时不选共享节点。
2. 先证明 namespace 不能满足版本、CRD、cluster-level API、生命周期或故障域需求。
3. 选择最小模型：namespace → 共享节点 vCluster → 私有节点/独立集群；每升一级记录额外人员成本。
4. 固定版本、镜像 digest、Kubernetes/CRD/CNI/CSI 兼容矩阵；禁止一次升级多个基础层。
5. 定义资源 tier：quota、LimitRange、PriorityClass、节点池、API QPS、卷和网络带宽。
6. 演练非生产备份恢复、凭据 overlap/撤销、宿主 API 故障、sync 延迟和单租户 noisy neighbor。
7. 灰度为 1 个沙箱→5%可信租户→25%→全量；每阶段至少一个完整业务窗口。
8. 设置停止阈值：sync 错误、API p99、Pod 启动、reconcile 延迟、失败撤销或恢复 RTO 超线即停止。
9. 每阶段记录配置、镜像、日志窗口、对象证据、回滚命令和 owner；只确认“Pod Ready”不得进入下一阶段。
10. 交付退出 runbook：暂停新增、导出状态、断开控制器、验证应用数据、吊销凭据、删除控制面与宿主容量。

## 延伸阅读与参考资料

- [vCluster What is vCluster](https://www.vcluster.com/docs/vcluster/overview/what-is-vcluster.md)
- [vCluster Shared nodes quick start](https://www.vcluster.com/docs/vcluster/get-started/shared-nodes.md)
- [vCluster Decide whether tenants share hardware](https://www.vcluster.com/docs/plan/choose-worker-node-model.md)
- [vCluster Docker (vind) quick start](https://www.vcluster.com/docs/vcluster/get-started/docker.md)
- [vCluster Security and tenant isolation](https://www.vcluster.com/docs/vcluster/overview/isolation.md)
- [vCluster v0.38.0 release](https://github.com/loft-sh/vcluster/releases/tag/v0.38.0)
- [vCluster v0.38.0 `config/config.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/config/config.go)
- [vCluster v0.38.1 release](https://github.com/loft-sh/vcluster/releases/tag/v0.38.1)
- [Kubernetes Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [Kubernetes Certificates](https://kubernetes.io/docs/tasks/administer-cluster/certificates/)

## 下一篇预告

系列正文到此结束。接下来应把矩阵改成平台 ADR：记录租户、owner、信任假设、支持版本、故障域、容量、备份恢复与下一次升级/轮换日期。
