---
layout: post
title: "集群舰队 GitOps · 第6篇：分片、容量与控制面饱和"
date: 2027-01-13
author: yucheng YAN
tags: ["fleet-gitops", "Argo CD", "sharding", "scalability", "Kubernetes"]
series: "fleet-gitops"
series_title: "集群舰队 GitOps"
series_order: 6
description: "把 Argo CD 扩容落到 cluster shard、缓存 watch、repo-server、队列、API 限速和故障域，不用一个经验公式替代测量。"
---

## 学习目标

- 分清 Argo controller 分片单位、cluster cache/watch 成本与 Application 数量。
- 识别 repo-server、状态队列、同步队列和 Kubernetes API 各自的饱和信号。
- 在限速、重试、退避、资源配额和高可用之间建立可观测的扩容顺序。
- 用失败域、滚动扩缩和回退路径验证舰队控制面，而不是只增加副本数。

## 前置知识

基线为 Argo CD v3.5.x，实验 Kubernetes 为 1.36–1.37。需要理解 list/watch、client-go 限流、Pod requests/limits、Deployment/StatefulSet 与 ResourceQuota。这里的 HA 指减少单点故障，不表示任意组件故障都不会导致状态变慢；Redis 是可重建缓存，不是 Git 或目标 API 的权威来源。

## 引子

控制面从“能跑”到“规模化”，最先碰到的通常不是 CPU 百分比，而是某一层开始排队：cluster cache 落后、repo-server 等待 fork/exec、controller 的 refresh 队列增长、Kubernetes API 开始限流，或 Git 请求反复重试。仅把 Application 数除以副本数得到一个承载值，会掩盖不同集群对象量、仓库规模、watch 事件率和渲染复杂度的巨大差异。

## 正文

### 分片以 cluster 为单位，但成本以对象和事件为单位

application-controller 分片分配的是集群，不是单个 Application。v3.5.x 支持 legacy、round-robin、consistent-hashing 等算法；其中 round-robin 与 consistent-hashing 在固定版本文档中仍标注为 alpha。可以按 Secret 手工指定 shard，也可以研究动态分布，但动态重分配和滚动扩缩本身会触发缓存重建，不能当作无代价的自动负载均衡。

每个被分配的控制器会通过 list/watch 维护 lightweight cluster cache。内存主要与监控的 resource type 和实际对象数量相关，watch 事件成本还与对象更新频率、batch 大小和网络有关。把一个“超大集群”放入十个 shard，并不会把其中对象拆开；若大部分 Application、API 类型和资源都集中在同一个目标集群，应先减少监控范围、拆分失败域或改善工作负载 churn，而不是机械增加 controller 副本。

分片均衡也不能只数集群数量。一个只有少量长稳资源的集群，与一个持续产生 Event、Job 或配置对象的集群，负载完全不同。容量记录应按 shard 同时包含所管 cluster、Application、缓存对象、API resource 类型、事件率、reconcile 延迟与内存，随后按观测值再调节，而不是预造线性公式。

### repo-server 是独立的 CPU、内存、文件系统工作负载

repo-server 克隆仓库并执行 Helm、Kustomize 或自定义工具。它面对的单位不是目标资源数，而是仓库大小、文件数、依赖解析、远端值、重复 revision、并发生成和生成时长。每个并发操作还可能 fork/exec 子进程；并行度不足会排队，并行度过高会造成 CPU 抢占、OOM 或线程失败。

v3.5.x 提供 `--parallelismlimit` 来限制并发生成，支持通过缓存和过期时间减少重复工作，也为命令执行设置超时。增加 repo-server 副本能扩展服务端并发，但若瓶颈是同一个远端 Git 主机、共享镜像仓库、单个巨型单仓或磁盘 I/O，副本只会复制等待。应分别观察生成请求、Git fetch/ls-remote、RPC 时长、进程内存、重启、临时盘和缓存命中，然后决定横向扩容还是缩小单次渲染。

固定仓库输入也有容量价值。不可预测的远端 base、分支头和动态 lookup 使缓存命中变差，排查难度上升。生产 fleet 应优先使用固定 revision，并让同 revision、同参数的结果可复现。清单生成失败时不要盲目延长所有超时；先确认是正常大渲染、子进程失控、仓库网络或 I/O 饱和。

### 队列、限速与退避是三种不同控制

controller 有独立的状态 reconcile 与同步处理队列；增加对应 processor 只会把更多工作送向下游，CPU、repo-server RPC 或目标 API 仍可能瓶颈。队列深度增长说明“到达率超过完成率”，队列工作耗时却可能指向单个慢集群。两者需要同时观察。

Kubernetes 客户端 QPS/burst 限制调节单客户端发送速率；API server 侧 Priority and Fairness 又决定集群总体如何处理请求。提高客户端限额不代表提高服务端容量，反而可能让重试同时冲击目标 API。Git、Argo 同步重试与 Kubernetes 读取也有各自退避，不应把它们都写成一个全局 retry。重试必须考虑幂等性：一次写请求已经成功但客户端超时，下一步应比较 resourceVersion、status 与 live 对象，而非凭“收到超时”继续盲打。

Application sync policy 负责应用级重试，controller 和 repo-server 的 RPC backoff、网络重建则是不同机制。平台侧应设置合理退避和并发上限，让单个仓库或 API 故障不占满共享 worker。没有所有舰队通用的倍率公式；先建立当前的 p50/p95 时延、错误率和重试次数，再以小步变更验证改善是否可持续。

### 配额既限制故障，也可能制造饥饿

为 controller、repo-server、Redis 和 API server 设置 requests/limits，使 Pod 具有可预测调度；同时在 Argo 命名空间使用 ResourceQuota 和 LimitRange 防止某个组件无限增长。Quota 过紧会把扩容直接变成 Pending，limit 过低会把高峰变成 CPU throttle 或 OOM。它们都需要与 HPA、PDB 和节点容量一起评估，不能只看 Deployment 的副本数。

v3.5.x HA 清单包含多个实例和 Redis HA，并通过 anti-affinity 要求跨节点分布。但三个 Pod 落在同一机架、同一故障域或同一个存储后端，副本数并不等于有效容错。控制面集群故障、应用控制器共享配置错误、Git 账号封禁、目标 API 网络策略失效，都可能同时影响多个 shard。HA 解决单进程故障；故障域分区与权限隔离解决配置、凭据和共享依赖的共因故障。

可按控制面故障域分组：例如把高变动仓库、长时同步、严格网络的舰队隔离到独立 Argo installation；把目标集群按凭据、区域或业务边界分 shard。独立 installation 会增加升级、审计与成本，但可缩小错误传播。共享 installation 则需要更严的 AppProject、destination、仓库凭据和 tracking 标识。选择取决于可接受爆炸半径，不是“副本越多越先进”。

### 渐进扩容只改变一个变量

容量演练先记录基线，再从低负载开始施加已知变动：增加一个仓库、增加一个集群、增加 Application 数或制造目标资源事件。每次只改变一个变量并记录前后。若 cache age 上升，先判断是某 shard watch 未连接、list 初始化慢，还是事件处理排队；若 manifest 生成变慢，先查 repo-server，而不是增加 controller processors。

当需要扩容，按瓶颈顺序执行：增加请求/内存或限制并发 → 验证稳定窗口 → 扩 repo-server 或 controller shard → 观察重分配与 cache rebuild → 确认队列和错误率回落。扩 container 不是唯一手段；拆单仓、减少 API 资源范围、降低不必要 reconcile、隔离大事件集群，通常能比单纯加副本更直接。任何调整都应保留旧值和回退命令；动态 shard 分布仍是 alpha，生产采用前需做滚动替换与故障演练。

### 指标与饱和信号

以下指标来自 Argo CD v3.5.0 metrics 文档；仅以名称和趋势判断，不假造健康阈值：

| 层 | 观察指标 | 饱和含义 |
|---|---|---|
| reconcile | `argocd_app_reconcile` | 单次对账分布变宽，需区分生成、缓存和 API |
| cluster cache | `argocd_cluster_api_resource_objects`、`argocd_cluster_cache_age_seconds` | 对象量或新鲜度持续增长，cache 初始化/事件处理可能吃紧 |
| 事件 | `argocd_cluster_events_total`、`argocd_resource_events_processing` | 更新流量与处理时间共同增长，单看事件总数不够 |
| 请求 | `argocd_app_k8s_request_total`、`argocd_kubectl_rate_limiter_duration_seconds` | 请求量、限流等待与重试同步升高，容易形成排队 |
| repo/Git | `argocd_git_request_total`、RPC/生成耗时 | 远端交互、重复生成或 fork/exec 拥塞 |
| Redis | `argocd_redis_request_duration` | 后端不再是“免费共享缓存”，需排查连接与大小 |
| 连接 | `argocd_cluster_connection_status`、API 失败 | 区分控制器负载与目标 API 网络/证书故障 |

还要把 Kubernetes 层指标放在一起：Pod CPU throttling、working set、重启、OOMKilled、临时盘、Pending、API server 429/超时、节点压力。Argo 界面长时间显示旧状态，可能是 cache age 上升，也可能只是 Application 没被该 shard 重新调和。跨层时间戳与错误日志比单个百分比更能定位原因。

## 动手实验

### 最小验证：先看饱和，再决定分片

```bash
kubectl -n argocd port-forward svc/argocd-metrics 8082:8082
curl -s http://127.0.0.1:8082/metrics | grep -E 'argocd_(cluster_cache_age_seconds|cluster_api_resource_objects|app_reconcile|resource_events_processing|app_k8s_request_total)'

kubectl -n argocd get pods -o wide
kubectl -n argocd top pods
kubectl -n argocd get resourcequota,limitrange
kubectl -n argocd describe statefulset argocd-application-controller
kubectl -n argocd get deploy argocd-repo-server -o yaml | grep -E 'replicas:|parallelismlimit|resources:'
```

将一个真实集群 Secret 在测试窗口内固定到低负载 shard，记录 cache age 与 reconcile 分布；然后在小型 kind 集群中增加资源类型或仓库生成并发，观察变化。不要用“删除后立即恢复”作为故障测试。先备份 Deployment/StatefulSet、ConfigMap 和 cluster Secret，再做滚动缩扩；验证每个 Application 在新 shard 上恢复比较能力，目标资源没有重复同步，最后才撤销变更。

## 常见误区与排障

- **增加 shard 后仍慢**：控制器按 cluster 分片，单个巨大集群不会被拆分。
- **CPU 高但只是少量应用**：大仓库生成、自定义插件或高事件资源可能主导成本。
- **全量提高客户端限额**：下游 API 未扩容时只会把排队从客户端移到服务端。
- **Redis 高延迟就无限扩大内存**：先区分请求量、缓存对象、网络和 GC；Redis 不是权威状态。
- **HA 副本全部重启**：检查拓扑、PDB、节点域和共享依赖，副本数不代表独立故障域。

## 自测题

<details markdown="1"><summary>1. 为什么十个 shard 不能保证改善单个大集群？</summary>
答案：分片单位是 cluster；单集群的 cache、watch 和应用仍主要落在一个 controller。</details>

<details markdown="1"><summary>2. Queue depth 与耗时分别代表什么？</summary>
答案：前者反映积压趋势，后者帮助判断单个工作是否变慢；两者需要和下游组件指标结合。</details>

<details markdown="1"><summary>3. 增大 QPS 为什么可能更糟？</summary>
答案：它只提高客户端发送能力，可能使 API server 限流、Redis、repo-server 或网络成为更早出现的共享瓶颈。</details>

## 延伸阅读与参考资料

以下 Argo CD 文档与源码固定到 v3.5.0：

- [High Availability、repo-server 与 controller 队列](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/high_availability.md)
- [Controller Prometheus 指标](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/metrics.md)
- [动态 cluster 分布（alpha）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/dynamic-cluster-distribution.md)
- [分片分配实现](https://github.com/argoproj/argo-cd/blob/v3.5.0/controller/sharding/cache.go)
- [Kubernetes API Priority and Fairness](https://kubernetes.io/docs/concepts/cluster-administration/flow-control/)
- [Kubernetes 配额与 LimitRange](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [容器资源 requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

## 下一篇预告

下一篇将把生成边界、资源所有权、分片与故障域收成舰队上线清单：先定义准入门槛，再进入回滚演练和持续审计。