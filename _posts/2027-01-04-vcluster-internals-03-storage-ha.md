---
layout: post
title: "vCluster 内部原理 · 第3篇：状态、HA 与生命周期"
date: 2027-01-04
author: yucheng YAN
tags: ["vcluster-internals", "vCluster", "etcd", "SQLite", "HA", "backup", "upgrade"]
series: "vcluster-internals"
series_title: "控制面隔离与多租户——vCluster 内部机制"
series_order: 3
description: "拆开 vCluster 0.38 的控制面状态、嵌入式与外部 backing store、HA、持久化、快照恢复和升级边界，验证控制面故障时工作负载为什么可能继续运行。"
---

## 学习目标

- 画出 API server、controller-manager、syncer、backing store 与宿主 kubelet 的状态边界。
- 说明嵌入式数据库、嵌入式/部署/外部 etcd、外部数据库的共享与持久化差异。
- 根据 backing store、replica 数和存储卷解释“副本数”不等于 HA。
- 设计 snapshot/restore、版本升级、控制面停止和 workload 连续性的验证证据。
- 对任何“支持某 backend”或“可在线升级”的结论标明精确版本与配置。

## 前置知识

需要理解 Kubernetes API、etcd/PVC、StatefulSet、leader election。本文基线固定为 **vCluster v0.38.0** 的 tag 源码；写作时最新稳定版本是 **v0.38.1**（2026-12-16），官方文档仍属于 0.38 线。补丁的官方 changelog 只增加/修复部分行为，例如避免快照恢复请求 label 泄漏到宿主对象、收紧凭据文件权限和 CoreDNS opt-in autoscaling；它没有改变本文表述的 backing-store 类型边界。这里的源码链接全部锁定 `v0.38.0`，不使用可漂移分支。数据库、etcd 与 HA 能力必须按实际 `vcluster.yaml`、chart rendering 和后端版本复核，不能由 CLI 版本号泛化。

## 引子

`vcluster` 看起来像一个 Helm workload，但租户 API 中的 Namespace、Deployment、Secret 并不是宿主 API server 的原生对象集合。它们被虚拟控制面保存在自己的 backing store 中；syncer 再把应落到宿主上的对象改写成物理名称并提交。于是出现两个容易混淆的真相：虚拟 API 的期望状态，以及宿主集群已经存在的物理工作负载。

控制面停止后，租户 API 可能不可达，宿主上的容器却仍能继续运行。这不是数据自动复制到了 kubelet，而是两层控制时钟被解耦：已创建 Pod 的运行由宿主 kubelet/容器运行时维护，新建、调度、状态同步和虚拟 controller 的调和依赖虚拟控制面。

## 正文

### 先分清三类状态

```mermaid
flowchart LR
  U[租户客户端] --> A[虚拟 API server]
  A --> B[backing store]
  A --> C[虚拟 controller-manager]
  C --> A
  S[syncer] <--> A
  S --> H[宿主 API server]
  H --> K[kubelet / CNI / CSI]
  H --> R[宿主 admission / controllers]
```

1. **控制面权威状态**：虚拟资源的 spec、status、resourceVersion、证书和服务账号等，写入 backing store。
2. **同步出去的物理状态**：Pod、Service、PVC 等被翻译后写入宿主 namespace；物理名称、owner metadata 与状态不应和虚拟对象逐字对等。
3. **运行时状态**：容器、网络 namespace、挂载点位于节点。租户 API 恢复后，syncer 再把可观测状态汇回去。

因此仅备份宿主 Deployment，可能漏掉租户 API 中的 CR、RBAC 和 controller 状态；仅备份 backing store，也不能替代持久卷数据本身。快照恢复的是控制面状态一致性，不等于跨租户卷里的应用数据自动得到备份。

### v0.38 backing store 矩阵

v0.38.0 `_backingstore.tpl` 的规则是：没有显式启用任何 store 时，视为**嵌入式数据库**；同时启用多个 store 会被 chart 拒绝。`config/default_extra_values.go` 还明确把 embedded database 标为 `Shared() == false`，其他 embedded/external/deployed etcd 与 external database 标为共享状态。

| backing store | v0.38.0 已核对含义 | HA 重点 | 典型持久化结论 |
|---|---|---|---|
| embedded database（默认，SQLite/kine） | 每个控制面 Pod 有自己的数据库 | 不应简单扩成多副本；chart 对它使用 Recreate，只有 leader 提供服务 | 需要持久化 control-plane data volume；卷丢失等于控制面状态丢失 |
| embedded etcd | 控制面进程/Pod 内运行的共享 etcd 模型 | 多副本必须满足选举、成员恢复和持久卷拓扑；副本数与成员健康都要验证 | 每个成员独立持久卷；不能只复制某个 Pod 的目录 |
| deployed etcd | chart 在宿主部署独立 etcd | etcd 拓扑、quorum、PDB/容量/升级各自验证 | 独立 PVC 生命周期不应随普通 control-plane rollout 误删 |
| external etcd | 连接租户以外的 etcd endpoint、TLS | 由外部系统承担成员与证书轮换；vCluster 只共享 endpoint | 依赖外部备份和恢复 SLO，同时防止错误 endpoint 跨租户混用 |
| external database | 通过数据源/connector 连接数据库 | 共享状态，依赖数据库自身 HA、迁移与连接池；connector 可能有版本/许可条件 | 保护连接凭据，备份数据库或使用经过支持的 snapshot 流程 |

“embedded”描述部署位置，不代表可随意删卷；“external”表示状态系统由 vCluster 之外运营，也不代表自动备份。特别是默认 embedded database，本地文件语义使两个 control-plane Pod 不能共享同一个权威。v0.38.0 持久化模板会在自动 volume claim 条件下渲染 StatefulSet；若 embedded database 退化为 Deployment 形态，策略模板要求 Recreate，源码注释明确“each pod has its own SQLite”，以禁止旧新 Pod 重叠服务。

### HA：先看 store，再看 Pod

StatefulSet 的默认 `highAvailability.replicas` 是 1。把它改为 3 后，以下条件才构成可验证 HA：

- backing store 是多个副本可共享的类型；
- 各副本拥有稳定身份、数据卷和可用仲裁；
- leader election 的控制面职责没有被重复执行；
- Service 只把流量送到已 Ready 的 API endpoint；
- 宿主故障域足以放开 Pod，使多个副本不落在同一节点、同一卷故障域；
- backup/restore 在“某成员已失败、某成员仍可访问”时可执行。

v0.38 配置默认包含 leaseDuration、renewDeadline、retryPeriod；这些只是选举时序，不会把 SQLite 变共享。也不要把 PDB、3 个 Pod 和外部负载均衡器相加成 SLA。验证要同时杀一个 control-plane Pod、断一个网络路径、暂停 store，再测 API 恢复时间与新建 Pod 是否可继续。

### 持久化、snapshot 与 restore

v0.38.0 `_persistence.tpl` 在 embedded database 或 embedded etcd 下允许 `volumeClaim.enabled: auto` 自动生成 data claim；也可显式给出 `volumeClaimTemplates`。要先检查渲染后的 PVC、`retentionPolicy` 和 StorageClass，而不是只看 chart values。Recreate、StatefulSet 删除和 PVC 删除是不同生命周期。

源码提供异步 `vcluster snapshot create`、`vcluster snapshot get` 和 `vcluster restore`。目标可为 OCI、对象存储或 control-plane 容器内路径；驱动不同，参数和凭据也不同。快照实现会对 backing store 建立 etcd 兼容读取并归档，但“命令存在”不证明某后端场景已支持。当前官方 docs 明确提示：已部署的 deployed-etcd 集群没有原地 snapshot/restore 迁移支持，且不支持随意原地修改 backing store 类型。唯一可操作能力应以当前版本文档的后端矩阵为准。

恢复时至少核对：目标名称/namespace、vCluster 版本、store 类型、CA 与 service CIDR、snapshot 来源完整性；再创建一次新对象，证明虚拟 API、syncer 和宿主 API 能共同前进。恢复成功不等于 PV 内容恢复，也不等于外部数据库中的应用密钥或 Secret 自动可用。

### 升级与回滚边界

v0.38.0 源码里 `vcluster upgrade` 的 Cobra `Short` 是“升级 vcluster CLI”，**不是升级某个虚拟集群**。租户控制面仍需通过所选 Helm/平台驱动升级 chart、镜像和配置。升级前保存 Helm values、render diff、chart appVersion、backing store 类型和快照；按支持矩阵逐次升级并执行恢复演练。滚动升级过程中，旧新控制面是否可同时读数据由 Kubernetes minor、store/schema 和转换逻辑共同决定，不能只靠 Helm `RollingUpdate` 字段。

v0.38 线当前文档已删除 k3s 发行版支持（v0.33 起），Kubernetes 是支持的 distribution；若文章或自动化仍假定 k3s 参数，这是版本迁移问题，不是随机升级故障。回滚前先判断：控制面写入的 schema 是否已被新版本前向修改；若不可安全读取，正确动作是恢复到同版本的快照或按迁移文档恢复，不是把 Pod image 回退。

### 控制面失败时，数据面为什么可能继续

已同步到宿主的 Pod 归宿主 kubelet 运行。缩容 vCluster 控制面不会自动要求节点删除所有容器；宿主 Service、EndpointSlice、容器网络与已挂载卷可继续服务已建立连接。但租户 Deployment controller、scheduler、syncer 无法推进：新 Pod 不会建立物理副本，重建已失败 Pod、API 查询、Secret 更新和策略对象变化都会被阻塞。长连接的可用性还要受探针、DNS 缓存、外部 LB 和宿主控制器影响。

因此连续性不是二元“alive/down”。验收应分别记录：旧连接成功、重启同 Pod 后成功、扩容副本、新建 Deployment、修改 Service、删除 node、恢复 API 后最终一致。只有控制面恢复后，虚拟与宿主对象之间再次达到 generation/UID/physical name 的一致，才可称恢复完成。

## 动手实验

仅在可销毁的测试集群执行。先准备可复现变量；`$HOST_CTRL` 必须是包含控制面工作负载和一个虚拟 workload 的宿主 namespace。

```bash
export HOST_CTX=<host-context>
export VC_CTX=<vcluster-context>
export HOST_NS=<vcluster-host-namespace>
export VNS=storage-ha-lab
export SNAPSHOT_URL=container:///data/storage-ha-snapshot.tar.gz

kubectl --context "$HOST_CTX" -n "$HOST_NS" get deploy,statefulset,pod,pvc -o wide
kubectl --context "$HOST_CTX" -n "$HOST_NS" get deploy,statefulset -o yaml | grep -E 'kind:|name:|replicas:|image:|volumeClaimTemplates:'

kubectl --context "$VC_CTX" create ns "$VNS"
kubectl --context "$VC_CTX" -n "$VNS" create deploy web --image=nginx:1.27 --replicas=2
kubectl --context "$VC_CTX" -n "$VNS" expose deploy web --port=80
kubectl --context "$VC_CTX" -n "$VNS" rollout status deploy/web --timeout=120s
kubectl --context "$HOST_CTX" -n "$HOST_NS" get pod -o wide
kubectl --context "$HOST_CTX" -n "$HOST_NS" get svc,pvc -o wide
```

记录 control-plane workload 的准确资源名和 PVC。若驱动与 selected backend 的官方矩阵支持，先执行快照；异步请求成功后再用 `snapshot get` 检查对象。

```bash
vcluster snapshot create <vcluster-name> "$SNAPSHOT_URL" --namespace "$HOST_NS"
vcluster snapshot get <vcluster-name> "$SNAPSHOT_URL" --namespace "$HOST_NS"
```

随后用已识别出的工作负载（下面的 `statefulset/<name>` 仅是占位）做一次破坏性实验：保存副本数，缩为 0，观察虚拟 API 与宿主 workload。

```bash
kubectl --context "$HOST_CTX" -n "$HOST_NS" scale statefulset/<name> --replicas=0
kubectl --context "$VC_CTX" -n "$VNS" get deploy,po,svc --request-timeout=5s
kubectl --context "$HOST_CTX" -n "$HOST_NS" get pod,svc -o wide

# 可选：在宿主建立的测试端点仍可达时重复探测，但不要把此结果当作所有 backend 的保证
kubectl --context "$HOST_CTX" -n "$HOST_NS" run continuity-probe --rm -i --restart=Never --image=curlimages/curl -- curl -sS -m3 http://<translated-service>

kubectl --context "$HOST_CTX" -n "$HOST_NS" scale statefulset/<name> --replicas=1
kubectl --context "$HOST_CTX" -n "$HOST_NS" rollout status statefulset/<name> --timeout=180s
kubectl --context "$VC_CTX" -n "$VNS" get deploy,po,svc -o wide
```

### 预期输出与判读

- 缩容前，宿主 namespace 应能看到物理 Pod 和物理 Service；虚拟 namespace 中名称通常更短、namespace 也不同。
- embedded database 单副本时，control-plane PVC 保留 API 状态；若 PVC/PV 被删除，不能假设宿主 workload 足以重建全部虚拟对象。
- 控制面为 0 后，虚拟 API 命令应因连接或超时失败；已同步 workload 是否继续响应取决于宿主 Pod、DNS/Service 与既有连接，不能预设 100%。
- 控制面恢复后，`get` 应重新可用，Deployment generation、Pod UID 状态和宿主映射对象应最终一致；若物理 Pod 已丢失，恢复后的 controller 才能重建。

## 常见误区与排障

| 现象 | 先检查 | 处理原则 |
|---|---|---|
| 三个 API Pod 却仍有单点 | backing store 类型、每 Pod 的数据卷、leader/etcd 成员 | 先证明状态共享和 quorum，再讨论 HTTP HA |
| PVC 仍在但数据不完整 | claim/volume UID、绑定 StorageClass、卷快照时间 | PVC 存在不等于应用数据版本正确 |
| 恢复后 API 可用，旧 workload 消失 | snapshot 时间点、syncer 日志、PV/PVC 映射 | 分开恢复 control-plane object 与数据卷 |
| `vcluster upgrade` 后集群未升级 | CLI `upgrade` 源码语义、Helm/driver release | CLI 升级和控制面版本升级是两项动作 |
| 控制面恢复后状态旧 | virtual generation、host physical resource、syncer restart/event | 以两个 API 的 live object 和时间线排障，不信 UI 缓存 |

### 清理

```bash
kubectl --context "$VC_CTX" delete ns "$VNS" --wait=true
# 若做过缩容，先确认控制面已恢复到原副本数
kubectl --context "$HOST_CTX" -n "$HOST_NS" get deploy,statefulset,pod,pvc
```

snapshot 存入容器路径或外部 bucket 时按组织保留策略删除；不要把可能含 Secret 的快照直接留在共享目录。

## 自测题

<details markdown="1">
<summary>1. 为什么把 embedded database 的副本数设为 3 不是自动 HA？</summary>

答案：每个 Pod 有自己的 SQLite 文件且不共享，副本之间不是同一权威状态；leader 选举不能把非共享数据库变成 quorum store。
</details>

<details markdown="1">
<summary>2. backing store 快照能否替代 PV 数据备份？</summary>

答案：不能。前者保护 Kubernetes 控制面对象，PV 内文件/数据库数据有不同快照与一致性生命周期。
</details>

<details markdown="1">
<summary>3. 控制面停止后已有 nginx 为何可能仍响应？</summary>

答案：宿主 kubelet、CNI、Service/Endpoint 与运行时已承载容器；虚拟 API 不可用不等于宿主数据面立即消失。
</details>

<details markdown="1">
<summary>4. v0.38 的 `vcluster upgrade` 升级什么？</summary>

答案：固定源码中它升级 CLI 二进制，不是任意名称的控制面 release；控制面须按 driver/Helm 流程升级。
</details>

## 延伸阅读与参考资料

官方资料（写作时对照 v0.38.1）：

- [vCluster Backing store](https://www.vcluster.com/docs/vcluster/configure/control-plane/components/backing-store)
- [Create snapshots](https://www.vcluster.com/docs/vcluster/operate/backup-restore/backup)
- [Restore snapshots](https://www.vcluster.com/docs/vcluster/operate/backup-restore/restore)
- [vCluster Architecture](https://www.vcluster.com/docs/vcluster/overview/architecture)
- [v0.38.1 release](https://github.com/loft-sh/vcluster/releases/tag/v0.38.1)

固定 v0.38.0 源码：

- [`_backingstore.tpl`](https://github.com/loft-sh/vcluster/blob/v0.38.0/chart/templates/_backingstore.tpl)
- [`_persistence.tpl`](https://github.com/loft-sh/vcluster/blob/v0.38.0/chart/templates/_persistence.tpl)
- [`default_extra_values.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/config/default_extra_values.go)
- [`snapshot/store.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/snapshot/store.go)
- [`snapshot/create.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/cmd/vclusterctl/cmd/snapshot/create.go)
- [`restore.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/cmd/vclusterctl/cmd/restore.go)
- [`upgrade.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/cmd/vclusterctl/cmd/upgrade.go)

未验证项：本文没有证明外部数据库产品的 RPO、任一 StorageClass 的故障域、API 正在写入时的应用一致性，也没有把 deployed-etcd 的内部快照机制写成受支持恢复入口。

## 下一篇预告

下一篇从宿主 namespace 出发追踪物理 Pod、Node 表示、Service/DNS/Ingress、存储类与网络类，并区分“虚拟 API 中存在”与“宿主 admission/controller 真正接管”。
