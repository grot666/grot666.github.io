---
layout: post
title: "Fleet 规模的 GitOps——边缘集群与控制面工程 · 第3篇：断线、缓存与最后已知状态"
date: 2027-01-10
author: yucheng YAN
tags: ["fleet-gitops", "GitOps", "Argo CD", "watch", "offline", "SLO"]
series: "fleet-gitops"
series_title: "Fleet 规模的 GitOps——边缘集群与控制面工程"
series_order: 3
description: "把长连接、控制器缓存、最后已知状态、Unknown 与 stale 分开，再为断线恢复、重试、状态信任和运维界面建立可验证契约。"
---

## 学习目标

- 说清 LIST/WATCH、`resourceVersion`、controller cache 与 Application `status` 的四层关系。
- 区分“目标确认异常”“控制面不知道”“读取的是上次快照”三种状态，避免把 `Unknown` 当作 Healthy 或 Degraded。
- 对一次断链给出最早失败点、最后成功观测时间、重连时间和首次成功比较时间。
- 判断 sync retry 能重试什么、不能对任意 HTTP 请求承诺唯一执行。
- 写出按集群、按 Application 和按 error family 分桶的 SLO，并据此设计灰色、过期和禁止操作的界面。
- 在一次可丢弃的 kind 实验中制造“控制面连不上目标”，证明现场变更不会被缓存替代，并确认恢复后补偿观察。

## 前置知识

需要理解 Kubernetes informer、`resourceVersion`、Argo CD Application 的 Sync/Health，以及基本 Prometheus 指标。本文固定 **Argo CD v3.5.x**，源码结论以 `v3.5.0` tag 为准；目标 Kubernetes 限定 **1.36/1.37**。这不是兼容矩阵承诺：实验前必须记录 controller 镜像 digest、目标 `Server Version` 和 kind node image，版本或行为不符时标为“需验证”。

所有实验只使用通用的 `management`、`target` kind 集群、示例 `Deployment` 和示例 Application，不包含任何内部项目名称。WSL 需要 Docker、kind、kubectl、jq。若目标不是一次性集群，不要照搬断链或 API 写入步骤。

## 引子

一次网络分区里，边缘 API 仍可能在正常运行；中央控制器却只知道上一次从 API 读到的对象。把“中央看不到”说成“现场坏了”，会错误触发重启、同步或人工修改。把缓存上的绿色说成实时健康，则会隐藏故障。两者的共同病根是：没有给状态标出它来自哪里、观察于何时、是否仍可依赖。

GitOps 的三份事实不能合并：Git 保存期望；目标 API 保存 live 对象；controller cache 与 Application status 是受网络和计算延迟影响的视图。只有当 controller 在受控时限内完成一次新的 API 读取和 reconcile，状态才可被称为 fresh。旧值仍可展示，但必须同时展示“最后已知”和年龄。

## 正文

### 1. 长连接只是观察机制，不是永远在线保证

Kubernetes 客户端先执行 LIST，获得当前对象集合和 `resourceVersion`，随后从该版本继续 WATCH，以较少的重复传输获得增删改事件。LIST/WATCH 的边界不能被界面上的连线隐藏：LIST 负责建立初始一致快照，WATCH 负责持续增量；断开后，客户端必须重新建立请求，并处理过旧资源版本、超时、401/403、TLS 和连接错误。

客户端重连不代表前一次连接没有丢事件。控制器应依赖 informer 的重列举和 `resourceVersion` 语义，而不是自己把看到的 event 逐条拼成数据库。轮流重试、退避和抖动则避免大量集群同时恢复时把 API Server 或控制器击穿。Argo CD v3.5.0 的 `controller/cache/cache.go` 使用 gitops-engine cluster cache 管理目标集群观察，并在未同步、集群不可用或设置变化时执行重建；这不是把 Redis 当作 Kubernetes 真相。固定源码见 [v3.5.0 `controller/cache/cache.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/controller/cache/cache.go)。

这里还要分清 watch 与 reconcile。watch 事件可更新内存 cache，却不一定马上触发昂贵比较；资源 `status` 高频变化也可能被优化规则忽略。相反，Application 刚被比较过，并不表示每个对象都在该瞬秒发生 GET，缓存可在 list-watch 契约内提供最近值。读数据时同时记录 API 对象的 `metadata.resourceVersion`、Application 的 `status.reconciledAt` 和连接错误，才能知道卡在观察、比较还是操作阶段。

### 2. 最后已知状态（LKS）必须附带来源和年龄

最后已知状态是“某次成功观察到的事实”，不是当前事实。它至少包含：对象或应用唯一身份、观测时间、观测路径、结果版本、连接结论和适用资源范围。`status.resources` 中的摘要、UI 资源树和内存 cache 都可能包含 LKS；Redis 只是可重建加速层，不能用来给目标赋予新的状态。

建议把展示模型拆成两个轴：

| 字段 | 含义 | 必须呈现 |
|---|---|---|
| Freshness | 此结果最近是否由 API 成功确认 | `observedAt`、年龄、阈值 |
| Outcome | 成功读取时的 Sync/Health | 原值，不能因超时自动改写 |
| Reachability | 网络、TLS、认证、授权是否正常 | 最近错误类型与时间 |
| Unknown reason | 为什么不能给新结论 | `unreachable`、`unauthorized`、`timeout` 等 |

例如，12:00 成功读到 Healthy，12:03 起连续超时。正确展示是“上次 12:00 Healthy；年龄 3 分钟；当前 Unknown（连接超时）”，而不是 12:03 仍显示纯绿色 Healthy，也不是伪造出 Degraded。stale 是 freshness 属性，`Unknown` 是结果轴的“无法判断”；Degraded 则需要工作负载状态证据。三者正交。

为了避免陈旧值被自动化误用，策略引擎应读取原始字段组合，而不是屏幕颜色。若 freshness 超过 SLO 且发布需要新鲜健康证明，应拒绝“批准”；若业务只读展示，可保留只读 LKS。后台缓存仍可服务排障，但写操作必须重新确认目的集群、凭据、generation 与当前资源。

### 3. 断开、恢复与操作重试不是一次握手

控制面断开时，不应把 Git 变更写进一个假的 live 状态，也不应让后台无限并发重连。正确顺序是：停止或暂停新操作；保留最后快照；给出明确失联原因；按退避加抖动重建 LIST/WATCH；恢复后先完成比较，再决定自动同步。

连接恢复前的 sync request 可能排队、终止或失败。Argo CD 的 sync operation retry 是应用操作层的重试策略，例如限制次数、退避与总窗口；它不把 Kubernetes API 请求变成恰好一次事务。一个 PATCH 超时也可能已经写入，第二次执行前应通过 live identity、generation、resourceVersion 或 operation state 判断结果。长连接恢复也不会自动证明下一步写请求有权限：读权限、写权限、TLS 和身份失效可在不同时间出现。

故障恢复应优先采用幂等资源和声明式目标，而不是重复执行有外部副作用的 hook。对于 hook、任务或 Job，应在 Application 的策略中明确重试语义和终态，观测 `operationState.phase/message`，避免仅凭 HTTP 5xx 或 UI 旋转判断“没有发生”。批量恢复要分组：先恢复少数目标并观察 API、controller、repo-server 三条 SLO，再逐批扩大；超过错误预算立即停止扩散。

### 4. 状态信任依赖来源链与冲突处理

“Argo CD 显示 Synced”至少说明一次 compare 认为 desired 与 cached/live 语义一致；它不证明目标网络此刻可达，也不证明所有依赖服务正常。反过来，UI Unknown 不等于目标应用停机。排障顺序必须从最接近来源处开始：直接读取目标 API，确认 controller 连接和权利，再看 cache、比较和 operation。

可信状态报告至少回答：谁在何时读取？用了哪一条 server 地址与身份？读取的是哪一个 generation/resourceVersion？后续是否成功观察新事件？若 API 可达但 Application 未更新，先检查 shard、list 权限、watch 错误、事件过滤和 cache sync；若 API 不可达，刷新不会创造真相。不要通过手工改 Application status、删除 Redis 或重启目标来让颜色变绿。

`kubectl get` 与 UI 差异并非矛盾，而是两条时间线。记录时应保留时间戳、上下文、资源版本和原始错误；只写“已恢复”会丢失反证据。状态冲突时，以直接 API 事实修正现场判断，同时保留 controller 视图来解释为何尚未汇报，二者可以并存。

### 5. 可观测性与 SLO 要覆盖新鲜度，不只覆盖错误率

建议至少采集并按 cluster hash、Application、controller shard、错误家族分组：连接成功率；LIST/WATCH 建立延迟与断开次数；最后成功观测年龄；reconcile queue 延迟；Application compare 时长；sync attempt 次数、退避后结果；分片负载与 pod 重启。Argo CD release-3.5 的 [Metrics 文档](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/metrics/)列出 controller 指标，但每个组织仍需补充“跨网络连接实际是否新鲜”的业务度量。

SLO 示例不是通用承诺：目标是“99% 的受管 Application 在 5 分钟内获得一次成功观察，断链小于 15 分钟时 95% 在连接恢复后 10 分钟内完成比较”。错误预算必须区分 outage、权利被撤销、恶意配置和 API 慢。只报 `Unknown` 数量，会混合 TLS 错误、DNS、401 与短暂 410。告警应用带原因和持续时长，并对大范围变化配置 correlation ID。

同时监控控制器自身。某个目标断链时，目标错误量可能上升但 controller 仍健康；所有目标同时重连时，controller CPU、工作队列与 API QPS 才是决定恢复速度的瓶颈。把“目标 stale”与“控制面拥塞”拆成两个错误预算，可以避免无限扩大重试把局部故障变成全局故障。

### 6. 操作员界面应把不确定性做成显式状态

列表用“最后一次确认/当前可达性/结果”三列，不用单一图标。状态卡片应展示：最近成功时间、年龄、错误 family、重试倒计时、下一次操作会做什么。LKS 可灰色底纹，但不要与 Healthy 的绿色共享视觉编码；Unknown 不能被 CSS 自动转成红色 Degraded。

允许的按钮也应随状态变化。fresh 为 false 时，自动审批暂停；“重试”必须展示它可能重放的 operation、影响范围和退避计划；“强制同步”不能先于权限、server、CA、身份的核对。给断链超过阈值的对象加上可复制证据块：`observedAt`、`resourceVersion`、controller shard、correlation ID 和脱敏 error。审计日志记录操作者选择“接受 LKS”或“等待 fresh”，而不是把颜色截图当审批依据。

## 动手实验

实验假设已把一次性 `target` 注册到 Argo CD，并存在非生产 `demo` Application。先保存目标 Secret 名称和真实 server 的基64值。只修改控制集群中的连接描述，不在生产执行。

```bash
set -euo pipefail
APP=demo
ARGO_NS=argocd
CLUSTER_SECRET=target-cluster
kubectl --context management -n "$ARGO_NS" get application "$APP" >/dev/null
GOOD_SERVER=$(kubectl --context management -n "$ARGO_NS" get secret "$CLUSTER_SECRET" \
  -o jsonpath='{.data.server}')
BEFORE_RECONCILED=$(kubectl --context management -n "$ARGO_NS" get application "$APP" \
  -o jsonpath='{.status.reconciledAt}')
BAD_SERVER=$(printf '%s' 'https://127.0.0.1:9' | base64 -w0)
# 仅在控制面把目标端点临时改为必然不可达的地址
kubectl --context management -n "$ARGO_NS" patch secret "$CLUSTER_SECRET" \
  --type merge -p "{\"data\":{\"server\":\"$BAD_SERVER\"}}"
```

等待下一轮 reconcile。记录控制面的最后确认值、目标 API 的 live 值，并用唯一注解只改变目标集群中的普通示例对象：

```bash
kubectl --context management -n "$ARGO_NS" get application "$APP" -o json |
  jq '{reconciledAt:.status.reconciledAt,sync:.status.sync.status,health:.status.health.status,conditions:.status.conditions}'
kubectl --context target -n demo-system annotate deploy/demo-api \
  fleet-test/changed-at="$(date -Iseconds)" --overwrite
# 直接目标 API 的事实仍然可读；中央控制器因断链无法确认它。
kubectl --context target -n demo-system get deploy/demo-api \
  -o jsonpath='{.metadata.resourceVersion}{"\n"}{.metadata.annotations.fleet-test/changed-at}{"\n"}'
```

**预期**：管理侧先后出现连接错误、超过刷新窗口后 freshness 失效；Application status 不应被当作目标现场的新真相。目标侧注解已经存在，证明“中央断开”与“目标修改失败”是两回事。不要将旧 `Synced/Healthy` 图标单独作为当前结论。

恢复原始 server，并测量恢复后的首次 reconcile：

```bash
kubectl --context management -n "$ARGO_NS" patch secret "$CLUSTER_SECRET" \
  --type merge -p "{\"data\":{\"server\":\"$GOOD_SERVER\"}}"
START=$(date +%s)
for i in $(seq 1 90); do
  T=$(kubectl --context management -n "$ARGO_NS" get application "$APP" \
    -o jsonpath='{.status.reconciledAt}' 2>/dev/null || true)
  [ -n "$T" ] && [ "$T" != "$BEFORE_RECONCILED" ] && break
  sleep 2
done
test "$T" != "$BEFORE_RECONCILED"
printf 'reconnected_at=%s reconciledAt=%s elapsed_s=%s\n' \
  "$(date -Iseconds)" "$T" "$(( $(date +%s)-START ))"
kubectl --context management -n "$ARGO_NS" get application "$APP" \
  -o jsonpath='{.status.sync.status}{"\n"}{.status.health.status}{"\n"}'
kubectl --context target -n demo-system annotate deploy/demo-api \
  fleet-test/changed-at- 2>/dev/null || true
unset GOOD_SERVER BAD_SERVER BEFORE_RECONCILED START T
```

此实验只验证观察和补偿，不验证目标写入成功。清理注解即可；kind 实验结束后删除两个 disposable cluster。

## 常见误区与排障

| 现象 | 先取证据 | 判断 | 不应做的事 |
|---|---|---|---|
| UI 绿色、直接 API 已变化 | live `resourceVersion`、`reconciledAt`、最后成功 watch | cache/reconcile 时滞或 freshness 超限 | 删除 Redis、改 live 对象迁就 UI |
| 全部目标 Unknown | controller 指标、工作队列、DNS/TLS 错误 | 可能是控制面或共享网络故障 | 同时全量重试 |
| 单目标 Unknown | cluster Secret、目标 API、token/audience、RBAC | 局部连接或凭据 | 授予 cluster-admin 试错 |
| Health 过期但现场可用 | 观测年龄、直接 API `conditions` | 目标正常、观测链路失效 | 把 Degraded 改成 Healthy |
| 恢复后久不更新 | LIST/WATCH、shard、权限、queue、reconcile 日志 | 观察重建或控制面拥塞 | 只反复 hard refresh |
| 操作超时后重试 | operation state、live generation、hook 语义 | 已写入但响应丢失，或仍未写入 | 无检查地重复非幂等 hook |

## 自测题

1. 为什么 `Unknown + stale=true + lastKnown=Healthy` 比单独 `Healthy` 更可信？
<details markdown="1"><summary>答案</summary>它保留历史 Outcome，也明确当前无法观察；单独 Healthy 容易被误解为实时确认。</details>

2. watch 恢复后是否保证旧事件逐条重放？
<details markdown="1"><summary>答案</summary>不保证操作员可见的逐条重放；正确性依赖资源版本、重新 LIST/WATCH 和最终一致状态。</details>

3. sync retry 失败是如何产生 blast radius 的？
<details markdown="1"><summary>答案</summary>大量集群、hook 或非幂等操作同时重试会放大 API 压力和重复副作用；必须有预算、抖动、分批和终止条件。</details>

4. UI 该何时允许绕过 freshness 发布？
<details markdown="1"><summary>答案</summary>只在预先定义的 break-glass 流程、明确记录风险与影响范围、且直接 API/RBAC 证据足够时，不应成为普通绿色按钮的默认行为。</details>

## 延伸阅读与参考资料

以下均为撰写时实际打开的官方文档或固定源码，不引用移动分支：

- [Kubernetes API Concepts：List、Watch 与 resourceVersion](https://kubernetes.io/docs/reference/using-api/api-concepts/#efficient-detection-of-changes)
- [Kubernetes Service Accounts administration](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)
- [Argo CD v3.5 Metrics：controller 指标](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/metrics/)
- [Argo CD v3.5 Application specification：retry 与 sync policy](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/auto_sync/)
- [Argo CD v3.5.0 固定 cluster cache 源码](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/controller/cache/cache.go)
- [Argo CD v3.5.0 固定 Application controller cache 实现](https://github.com/argoproj/argo-cd/blob/v3.5.0/controller/cache/cache.go)

## 下一篇预告

下一篇把“连接状态”继续追到最小信任单元：ServiceAccount TokenRequest、CA/server 证书轮换、注册、撤销、密钥分发与 break-glass。断链可暂时接受，未经设计的永久凭据和不受控的 blast radius 则不能接受。
