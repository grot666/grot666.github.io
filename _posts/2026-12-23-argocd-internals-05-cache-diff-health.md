---
layout: post
title: "Argo CD 从会用到懂原理 · 第5篇：缓存、Diff、资源树与健康判断"
date: 2026-12-23
author: yucheng YAN
tags: ["argocd-internals", "Argo CD", "cache", "diff", "health"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 5
description: "从 controller 的 list-watch 缓存到资源树、diff 归一化与 Lua 健康判断，区分控制面快照和 Kubernetes API 的实时事实。"
---

## 学习目标

- 说清 application controller 的集群缓存、资源树和最终 Sync/Health 展示各是什么。
- 理解 diff 不是简单 YAML 字符串比较，以及 normalization、ignoreDifferences 在哪里介入。
- 分清 tracking annotation、instance label、installationID 和资源身份的作用。
- 为自定义资源写出检查 conditions 与 `observedGeneration` 的健康脚本思路。
- 遇到断网、watch 中断或“kubectl 与 UI 不一致”时，先辨别陈旧数据，再选择失效策略。
- 完成实验后，能同时报告 API 侧 `resourceVersion/generation`、Application `reconciledAt` 和 controller 日志时间窗，并给出可由他人复核的、含反证据的结论。

## 前置知识

需要知道 Kubernetes informer 的 list-watch、`resourceVersion`、ownerReference、`status.conditions` 和 Application 基本概念。实验要求 WSL 有 `kubectl`、`argocd`、`jq`，且对一个非生产 Application 有只读权限。本文固定 **Argo CD v3.5.0**；Kubernetes 场景限定为 **1.36 或 1.37**，因为二者都提供稳定的资源版本与 SSA 语义，但不可将 1.36 与 1.37 的 API 兼容性自动等同于 Argo CD 的支持矩阵。

量化的版本门槛是：controller 镜像必须确认为 `v3.5.0`，服务端 minor 必须为 36 或 37。执行 `argocd version --client` 和 `kubectl -n argocd get deploy argocd-application-controller -o jsonpath='{.spec.template.spec.containers[0].image}'`。若实际值不同，本文的 CLI 字段与状态输出标为**需验证**；不要把移动分支当固定结论。

## 引子

一次发布后，直接 `kubectl get` 已经显示新版 Pod，但 Argo CD UI 仍给旧的资源树，甚至还报 Progressing。人们常把这称为“Argo CD 缓存不刷新”。这个名字只说中一半：UI 的树来自 controller 对集群状态的观察，API Server 返回的是当前持久化事实；二者之间还有 list/watch、事件过滤、比较缓存和刷新请求。

排障顺序应当是：确认 API Server 上是什么；确认资源是否被 Argo CD 跟踪；确认 controller 的 watch 是否收到；再判断本次比较是否被缓存或 normalization 改写。不要一开始就重启 controller。

## 正文

### controller 的缓存不是 Redis 的同一个缓存

Argo CD 以 Application controller 为观察者。`controller/cache/cache.go` 通过 gitops-engine 的 cluster cache 为每个目标集群建立 informer 式 list/watch 状态；初始 LIST 后持续 WATCH，`GetManagedLiveObjs` 再从缓存里取目标对象或依赖资源。另一个重要层次是 Argo CD 的 app-state/diff cache，HA 文档同时提醒 Redis 只是可重建的、一次性缓存，真正业务状态仍在 Kubernetes 对象中。

因此，“删 Redis”与“重建 cluster cache”不是同义操作。Application controller 的内存 cluster cache 保存实时对象副本；忽略某类更新、controller 离线、API 权限变化，都会影响它能否收敛。源码显示设置变化、集群不可用及强制刷新路径可调用 `Invalidate()`，初始化时则执行 `EnsureSynced()`：缓存必须先建立初始视图，之后才对资源树提供一致基础。

资源树还不是所有缓存对象的原样堆叠。`GetManagedLiveObjs` 只选 tracked 或相关对象，随后生成父子关系；UI/CLI 中看到的 Deployment、ReplicaSet、Pod 是这一视图。Application 的 status 只保存资源摘要和条件，不等于一份可以永久信任的集群数据库。

### tracking 决定“这是谁的资源”

v3.5.0 默认说明 `annotation` 跟踪方式使用 `argocd.argoproj.io/tracking-id`，值同时编码 Application 与资源身份；`annotation+label` 额外写 `app.kubernetes.io/instance` 供其他工具读取，但仍用 annotation 跟踪；`label` 才只依赖 instance label。label 有 63 字符限制，也容易与 Helm/operator 使用的同名 label 冲突。

annotation 不是越多越好。如果 annotation 指向的 group/kind/name/namespace 与资源自己不一致，Argo CD 不能把它纳入该 Application 的 sync/prune 判断；复制工具带着 annotation 复制对象就是典型场景。

多个 Argo CD 实例管理同一集群时设置 `installationID`。它会额外在资源上留下 `argocd.argoproj.io/installation-id`，避免同名 Application 之间误认。`installationID` 不是 Kubernetes 集群 ID，也不是 tracking-id 的替身。

### diff：先归一化，再比较语义

`controller/state.go` 的 `CompareAppState` 先通过 repo-server 得到 desired manifests，再 `NormalizeTargetObjects`，设置 tracking metadata，取得 live 对象，建立 diff 配置，才计算 sync 状态。文本 diff 只是展示结果，不代表内部只比较 YAML 行。

v3.5.0 的默认 legacy diff 是 live、desired、`last-applied-configuration` 三方比较；开启 Server-Side Apply sync option 时文档称结构化合并 diff 会介入，但该策略已标为 discontinued；Server-Side Diff 从 v3.1 稳定，通过 dry-run SSA 预测 live 状态并可让 admission 参与。`ignoreDifferences`、managedFields manager、JSON pointer/JQ 规则以及系统默认忽略的 `resourceVersion`、`generation`、`managedFields` 会把非期望噪声移出比较。不要用“资源原样不同”直接等于 OutOfSync。

### Health 是 policy，不是 controller 的 wish

Resource Sync 与 Health 是两条状态轴：Sync 说 desired/live 是否一致，Health 说 Kubernetes 控制器当前给出的运行结论。自定义资源没有统一 status，Argo CD 文档要求通过 Lua 检查 CRD 自身的 conditions。

先判断 generation：如果 `.status.observedGeneration < .metadata.generation`，控制器还没处理当前 spec，应返回 Progressing/Unknown，不能重复旧的 Healthy。若某条件对当前 generation 为 False 且属于终结性失败，再返回 Degraded。下面是思路示例，实际 `type/reason` 必须来自该 CRD 的控制器契约：

```lua
hs = {status = "Progressing", message = "waiting for controller"}
if obj.metadata.generation ~= nil and obj.status ~= nil and
   obj.status.observedGeneration ~= nil and
   obj.status.observedGeneration == obj.metadata.generation and
   obj.status.conditions ~= nil then
  for _, c in ipairs(obj.status.conditions) do
    if c.type == "Ready" and c.observedGeneration == obj.metadata.generation then
      if c.status == "True" then
        hs.status = "Healthy"
        hs.message = "ready for current generation"
      elseif c.status == "False" then
        hs.status = "Degraded"
        hs.message = c.message or c.reason or "not ready"
      end
    end
  end
end
return hs
```

### 资源树如何从对象变成关系

controller 并不把每次 list 到的对象都直接展示为树节点。它会建立资源键，区分 namespace 内与 cluster-scoped 的对象，再结合 ownerReference 等关系把 Deployment、ReplicaSet、Pod 组织起来；若对象是目标清单中的资源， tracking metadata 决定 Application 归属；若对象只是被目标控制器创建的依赖，则作为关联子资源出现。树中“可见”与“受该应用管理”不是等价概念。

这一区分对 prune 很重要。dependent Pod 通常不是 Git 中直接声明的目标对象，不能因为它在资源树里就把它加入期望清单，也不能因为 Pod 的 status 变化而让 Deployment 的 Spec 变成 OutOfSync。owner 的现有状态用于判断健康与关系，目标清单仍是同步语义的基线。排障时应先问三件事：对象有没有 desired 身份；对象有没有被 tracking 识别；对象是 owner 还是 dependent。

资源从 API 事件进入 cache 后，还要经过 ignored update 判断。controller 只在需要时请求比较；系统级 `ignoreResourceUpdates` 主要降低“status 高频变化导致 Application 高频重算”的压力。因此缓存对象已换成新内容、Application 的 `reconciledAt` 尚未变化，可能是高层比较尚未被触发，并非 list-watch 失败。反过来，`reconciledAt` 更新也不保证每个资源都在该瞬间重新 GET，因为无变化时可能复用 cluster cache。

### 失效范围要和证据对应

普通 refresh 主要要求重新计算 Application 状态；hard refresh 还要求丢弃更持久的 manifest/state 类缓存；cluster cache 的失效则涉及重新列举和同步目标集群。具体开关由 controller 设置与源码路径共同决定，不能只凭 CLI 名字推断所有层都被清空。文档中 Redis 可安全重建，cluster cache 仍以 controller 进程和 list/watch 为边界。

因此先收集最小证据：Application `reconciledAt`、目标资源 `resourceVersion`、controller 对该 API 的日志、自己当前用户的 list 权限。若直接 GET 已经变化而 Argo CD 资源树不变，优先检查事件过滤和 cache sync；若直接 GET 本身超时，调用 hard refresh 也不会跨越网络故障。若只有 Diff 不变但资源树已更新，则看 normalization、ignored field 和 diff cache，不应删除 controller Pod。

### 离线陈旧和失效

watch 断开时，缓存天然可能落后。不要把旧快照写回 API，也不要手工伪造 status。先用直接 GET 验证；随后看 controller 日志中的权限、TLS、watch/list 错误。`resource.respectRBAC` 可配置为空（关闭）、`normal`、`strict`，表示只 watch controller 确实有 list 权限的资源；授权不完整时，“没出现在树中”可能不是缓存故障。

`ignoreResourceUpdates` 会跳过某些 watched 字段变化引起的 reconcile，默认始终忽略 generation/resourceVersion/managedFields。它不是删除 live cache 内容：只是减少重算。硬刷新适合“UI 无法获得新比较结果”；如果权限和网络未恢复，刷新只会得到更明确的错误。controller 重启会重建 cache，但应放在诊断之后。

## 动手实验

### 实验环境与版本门槛（WSL bash）

变量必须指向一个已由 Argo CD 管理、你有读权限的非生产 Application；只观察，不删除或重写资源。先核验版本，失败就停止：

```bash
set -eu
kubectl version -o json | jq -e '(.serverVersion.minor|capture("^[0-9]+")|.0) as $minor | .serverVersion.major == "1" and (($minor == "36") or ($minor == "37"))' >/dev/null
kubectl -n argocd get deploy argocd-application-controller -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}' | grep -E '[:@]v?3\.5\.0([@-]|$)'
```

随后设置实验变量：

```bash
export ARGO_NS=argocd
export APP='demo-app'         # 读权限下的通用名称，替换为你的 Application
export RES_NS='demo-system'
export RES_KIND='deployment'
export RES_NAME='demo-api'
```

### 对照缓存资源树与直接 API

```bash
# Application status 中 controller 持久化的资源摘要
kubectl -n "$ARGO_NS" get application "$APP" -o json |
  jq --arg k "$RES_KIND" --arg n "$RES_NS" --arg x "$RES_NAME" \
    '[.status.reconciledAt, (.status.resources[] | select((.kind|ascii_downcase)==$k and .namespace==$n and .name==$x) | {kind,namespace,name,status,health,version,requiresPruning})]'

# 绕过 Argo CD 比较/展示层，直接从 API Server 读取 live 对象
kubectl -n "$RES_NS" get "$RES_KIND" "$RES_NAME" -o json |
  jq '{resourceVersion:.metadata.resourceVersion,generation:.metadata.generation,observedGeneration:.status.observedGeneration,conditions:.status.conditions}'
```

**预期输出：**第一条 JSON 的资源摘要可同时含 `Synced/Healthy` 等；第二条直接显示 API Server 的 `resourceVersion`。离线、watch 未同步或 controller 未 reconcile 时，两边 version/generation 或条件可能不一致，这不是需要立刻修复的“数据损坏”，而是旧快照证据。

### 请求一次 hard refresh 并观察恢复

```bash
before=$(kubectl -n "$ARGO_NS" get application "$APP" -o jsonpath='{.status.reconciledAt}')
kubectl -n "$ARGO_NS" annotate application "$APP" argocd.argoproj.io/refresh=hard --overwrite
for i in $(seq 1 30); do
  current=$(kubectl -n "$ARGO_NS" get application "$APP" -o jsonpath='{.status.reconciledAt}')
  [ -n "$current" ] && [ "$current" != "$before" ] && break
  sleep 2
done
printf 'before=%s\nafter=%s\n' "$before" "$current"
```

**预期输出：**`after` 比 `before` 更新，annotation 通常被 controller 消费后消失；若没有变化，记录 controller 日志和权限错误。此实验只要求刷新，不能证明资源写入一定成功。

### 清理

```bash
kubectl -n "$ARGO_NS" annotate application "$APP" argocd.argoproj.io/refresh- 2>/dev/null || true
unset ARGO_NS APP RES_NS RES_KIND RES_NAME before current
```

## 常见误区与排障

| 现象 | 先取证据 | 判断与下一步 | 禁止的快捷结论 |
|---|---|---|---|
| UI 与 `kubectl` 不一致 | 比较 `.status.reconciledAt`、live `resourceVersion/generation`、controller 日志 | status 旧则检查 list/watch、refresh；status 新仍不同则检查事件过滤 | 不要先重启 controller |
| 资源树缺对象 | 读取 tracking annotation/label、`respectRBAC` 和当前身份的 list 权限 | 非自引用 annotation、RBAC 过滤或未被跟踪都会使对象不参与比较 | 不要手工补 tracking 元数据 |
| 树更新但仍 OutOfSync | 查看 normalized desired/live diff、`ignoreDifferences`、manager | 说明缓存可见，只剩语义比较、忽略规则或 admission 默认值 | 不要把 YAML 字符串差异直接当故障 |
| 健康状态旧或反复 | 比较 spec generation、`observedGeneration`、condition type/reason | 当前 generation 未观察时应等待；规则必须匹配 CRD 契约 | 不要把所有 `False` 写成 Degraded |
| watch/连接中断 | 记录 TLS、API 超时、watch/list 错误和恢复后的 reconcile 时间 | 网络恢复后验证失效是否重建；Redis 不能修 API/权限断链 | 不要把 stale cache 手工回写为 live |

表中的每一步都要求保留时间戳。只有同一时段内的 API 事实、controller 日志和 Application 状态同时对齐，才能把“陈旧”与“错误判断”区分开。

## 自测题

1. UI 显示 Healthy，直接 API 显示新 generation 的 `observedGeneration` 尚未跟上，应如何判断？

<details markdown="1">
<summary>答案</summary>
UI 可能读取旧的 health 快照。当前 generation 的 spec 尚未被 CRD controller 观察，应按 Progressing/Unknown 处理，待 status 更新后再比较。
</details>

2. annotation 与 label 两种 tracking 中，哪个不是 v3.5.0 默认且更受 63 字符限制？

<details markdown="1">
<summary>答案</summary>
纯 `label` 跟踪更受 `app.kubernetes.io/instance` 标签值 63 字符限制；v3.5.0 文档列出的默认是 `annotation`。
</details>

3. hard refresh 后 `reconciledAt` 不变，下一步优先看什么？

<details markdown="1">
<summary>答案</summary>
先看 controller 日志、Application conditions、API 连接与 list 权限，以及 `resource.respectRBAC`，而不是立即重装 Argo CD 或修改 live 对象。
</details>

## 延伸阅读与参考资料

- [Resource Tracking（Argo CD v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/resource_tracking.md)：tracking-id、label、installationID、self-reference。
- [Resource Health（v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/health.md)：Lua、conditions、observedGeneration。
- [Diff Strategies（v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/diff-strategies.md)：legacy、structured merge、server-side diff。
- [Reconcile Optimization（v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/reconcile.md)：资源更新忽略与刷新事件。
- [controller/cache/cache.go（v3.5.0 源码）](https://github.com/argoproj/argo-cd/blob/v3.5.0/controller/cache/cache.go) 与 [controller/state.go（v3.5.0 源码）](https://github.com/argoproj/argo-cd/blob/v3.5.0/controller/state.go)：list/watch cache、invalidate、compare 的实现入口。
- [argocd-cm.yaml（v3.5.0 固定示例）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/argocd-cm.yaml)：respectRBAC 与 ignore-resource-updates 配置语义。

## 下一篇预告

下一篇从 `.operation` 开始，追踪手工/自动触发如何生成 `status.operationState`，再把 sync options、retry backoff、hooks/waves 与 SSA 的 `managedFields` 串成一次操作的完整生命周期。
