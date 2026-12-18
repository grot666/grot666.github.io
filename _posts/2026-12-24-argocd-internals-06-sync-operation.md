---
layout: post
title: "Argo CD 内部原理 · 第6篇：Sync Operation 的生命周期"
date: 2026-12-24
author: yucheng YAN
tags: ["argocd-internals", "Argo CD", "sync", "server-side-apply"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 6
description: "从 Application.operation 到 operationState，解释 sync 触发、选项、retry、waves/hooks、失败恢复和 SSA managedFields。"
---

## 学习目标

- 分清 Application 的 `.operation` 请求与 `.status.operationState` 运行记录。
- 识别 manual sync、auto-sync、self-heal 如何把同一个操作引擎启动起来。
- 读懂 phase、sync result、message、retryCount、startedAt/finishedAt。
- 正确书写 v3.5.0 中的 SSA、CreateNamespace、SkipDryRunOnMissingResource、RespectIgnoreDifferences 选项。
- 在失败或冲突后根据原因恢复，并检查 SSA 管理器在 `managedFields` 中的归属。

## 前置知识

需要知道 Kubernetes merge patch、Deployment conditions、Application 和 dry-run 的基本行为。实验仅限非生产、具备写权限的 Application。本文固定 **Argo CD v3.5.0**，Kubernetes 场景为 **1.36 或 1.37**；这些版本的 SSA/managedFields 语义适用，但 Argo CD 支持矩阵仍必须另查部署发布说明。

量化版本门槛：controller 镜像必须为 `v3.5.0`，服务端 minor 为 36 或 37。先运行 `argocd version --client`，再读 controller 镜像 tag/digest；字段名、phase 枚举或 CLI flag 不同，属于**需验证**，以部署版 CRD/OpenAPI 为准，不能从报错倒推固定源码。

## 引子

点击 Sync、执行 CLI，或者 auto-sync 检测到 OutOfSync，三者最终都不会直接“逐个 apply”。controller 先收到一个请求对象，再把它复制并推进为运行状态，最后把结果、版本、资源结果和重试次数留在 Application status 中。

真正的排障线索是这条时间线：`operation` 是意图，`operationState` 是执行事实，`syncResult.resources` 是逐资源结果，live cluster 与 Git 则提供结果之外的证据。只看 UI 顶部 Succeeded，或只删 `.operation`，都会丢掉边界。

## 正文

### `.operation` 与 `status.operationState`

v3.5.0 的 Application 类型定义中，`Operation` 至少包含：

```yaml
operation:
  initiatedBy:
    username: release-lab
  sync:
    revision: <目标 revision>
    prune: false
    dryRun: true
    syncOptions:
      - ServerSideApply=true
  retry:
    limit: 2
    backoff:
      duration: 5s
      factor: 2
      maxDuration: 1m
```

这里的 `sync` 是 `SyncOperation`：有 `revision(s)`、`prune`、`dryRun`、`syncStrategy`、资源筛选 `resources`、`source(s)`、`manifests` 与字符串数组 `syncOptions`。顶层 `retry` 是 `RetryStrategy`，不是 `SyncOperation` 的子字段。

controller 的 `processRequestedAppOperation` 看到 `.operation` 后，调用 `NewOperationState(*app.Operation)`，将原始请求保存进 `.status.operationState.operation`。运行期写回 phase/message/result/timestamps/retryCount；结束时请求字段可以被清理，状态仍作为历史结果。手工终止是“请求终止”，不等于 API 写入自动回滚。

常见 phase 为 Running、Terminating，以及终态 Succeeded、Failed、Error。Failed 表示操作执行得到同步失败结果；Error 通常代表 controller/API/流程层错误。字段的具体 phase 枚举由 gitops-engine 同步阶段定义，排障时仍以部署 CRD 与 status 原值为准。`Completed()` 之类源码语义用于控制自动化，不应由 message 猜测 phase。

### 请求被接受不等于资源已写入

在 `.operation` 出现后，controller 还要等待当前操作检查、生成/比较状态、目标 revision 解析和同步任务建立。operationState 已变为 Running，通常只表示流程开始，不证明 Kubernetes API 已收到任何 PATCH。仓库 revision 也可能与 Application 当前 `targetRevision` 不同，因此每次审计都要同时保留 operation 中的 source/revision 和 result 中实际记录的 revision。

若 controller 重启，Application 本身持久化的是请求与 status，真正的 goroutine 不会跨进程保存。重启后的 controller 必须重新读取对象状态并决定是否继续、重试或终止；不能用“进程重启后 phase 仍是 Running”推断旧 worker 继续在后台工作。此处最可靠的是事件时间、controller 日志和 operationState 的最后更新时间共同判断。

`dryRun` 同样是 operation 语义，而不是只供 UI 灰显按钮使用。API 请求通过 dry-run 后可能验证 schema、admission、hook 依赖与计划，但不会得到真实 resourceVersion 或完整的所有权变更。把它作为上线前检查时，应明确其局限：真正 write 仍可能受后来发生的 webhook、配额、网络或并发修改影响。

### manual 与 automated 走到同一个状态机

手工 `argocd app sync` 或写 `.operation` 是显式意图。auto-sync 则由 `autoSync` 检查 Application 是否 OutOfSync，再构造带 `InitiatedBy.Automated=true` 的 Operation。v3.5.0 源码还复制 self-heal attempts，避免每轮自愈丢失同一 revision 的上下文。手工操作可由用户指定资源子集、prune 或 dry-run；自动操作则由 Application policy 决定。两种入口最终写回同样的状态字段，便于统一审计。

自动策略的开关在 `spec.syncPolicy.automated`。`prune`、`selfHeal`、`allowEmpty` 分别控制删除、live drift 自愈和空 desired；没有 `prune` 时，manual prune 仍是另一种明确请求。文档还约束 automated sync 只在需要时启动，并不会对同一 revision/参数无限重复；self-heal 有自己的超时和退避。ApplicationSet 管理的 Application 暂时切换自动同步时，不能假设直接改子 Application 会持续生效。

因此同一 Succeeded operation 必须同时确认是谁发起：`initiatedBy.automated`、用户名、实际 revision 和 params，而不只是 phase。

### sync options 的精确位置和语义

这些选项在 Application 层应写为 `spec.syncPolicy.syncOptions`，一次性操作可写进 `operation.sync.syncOptions`。它们是大小写敏感的 `key=value` 字符串。

- `ServerSideApply=true`：controller 使用 SSA。v3.5.0 文档明确实现相当于 `kubectl apply --server-side --force-conflicts`；它不是只改 diff 字符串。启用后 Argo CD 的 SSA manager 会参与字段所有权。
- `CreateNamespace=true`：目标 `spec.destination.namespace` 不存在时创建 namespace。子资源的 `metadata.namespace` 必须相同或省略；生成的 namespace 默认通常不与普通应用资源完全同等管理，给 managed namespace metadata 和 ownership 赋予额外语义时要谨慎。
- `SkipDryRunOnMissingResource=true`：处理 CRD 与 custom resource 同批出现时，若目标 API 尚不存在，可以跳过那次资源 dry-run；CRD 已存在时 dry-run 仍执行。它不是关闭全部校验。
- `RespectIgnoreDifferences=true`：把 `spec.ignoreDifferences` 的规则延伸到同步阶段。默认 ignoreDifferences 只参与 diff/live desired 比较；apply 原本仍可把 desired 写下去。该选项只对已存在的资源有效，新建资源仍按 desired 原样应用。

不应只因“想少报 OutOfSync”就同时打开这些选项。SSA 影响冲突所有权，CreateNamespace 影响集群级边界，SkipDryRun 影响时序，RespectIgnoreDifferences 影响真正写入字段。

### Retry、backoff 与 limit

`syncPolicy.retry` 示例可配置：

```yaml
spec:
  syncPolicy:
    retry:
      limit: 5
      refresh: true
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

v3.5.0 类型定义确认 `limit=0` 表示不重试；固定文档说明自动重试中 `-1` 表示无限。源码公式是 `duration * factor^retryCount`，并以 `maxDuration` 封顶，默认单位为秒，也接受 `2m`、`1h`。`refresh: true` 表示重试时允许取得新 revision，而不是永远锁在第一次 revision；这会改变“重试”和“重启部署内容”的含义，升级时不要混在一起谈。

retryCount 不是资源 apply 次数：它是 operation 级重试轮次。某次资源已 apply 成功、下一资源失败，之后重试并不意味着集群会整体回滚。判断是否要继续重试，还要辨别失败是否可自愈：暂时性的 API 超时、CRD 尚未就绪适合有限重试；schema 永久不兼容、hook 命令确定失败则不应将 `limit` 增大来隐藏根因。

自动重试还有一个容量影响。短 duration、低 cap 与 `limit: -1` 会持续产生仓库解析、dry-run 和 API 请求；多个 Application 同时失败时，应使用合理 factor 和 maxDuration，避免形成控制面脉冲。`refresh: true` 会改变每轮比较的 revision，因此值应与发布策略一起审查，而不是当作单纯的网络重试开关。

### waves、hooks 只组织顺序，不制造事务

sync phase 将 BeforeSync/Sync/AfterSync/SyncFail/BeforeHookCreation 等 hook 放到不同阶段；wave 是同一阶段内的排序整数，较小值先处理。controller 等待该波次资源健康/complete 后再进入下一波；hook annotation、delete policy、失败终止行为分别需要查该资源的 Hook/YAML 契约。

这不是数据库事务：前一波已经写入时，后一波失败不会自动撤销前一波。幂等、可重复的 Job/迁移 hook 才适合自动 retry；不可重复的脚本应使用明确的外部任务 ID 或运行记录。

### 失败恢复与 SSA managedFields

先读 `status.operationState.message` 和 `syncResult.resources`，再读对应 live 对象事件。Revision 过时、dry-run admission 拒绝、wave 等待、hook 失败、SSA ownership conflict 是不同恢复路径：更新 source、修 webhook、修 CRD 时序、修健康脚本或协调 field manager，不能统一靠强制同步。

SSA 后查看 `.metadata.managedFields`：记录包含 `manager`、`operation: Apply`、`apiVersion` 和 `fieldsV1` 字段集合。`ServerSideApply=true` 会用 Argo CD controller manager 并强制冲突，意味着人类或另一控制器若也修改同一字段，控制权会被转移，下一次彼此都会再次碰撞。managedFields 由 API Server 维护，不是 Git 里可手工伪造的权属声明。

安全恢复顺序是暂停自动化或固定 revision、确认资源当前 owner、修正 Git 和写入流程、再用 dry-run 验证，最后授权实际 sync。不要用清空 `managedFields`、删除 live resource 作为快捷方式。

## 动手实验

### 实验环境与版本门槛（WSL bash）

先确认非生产集群的版本，再设置变量。任一断言失败即停止，不改 live：

```bash
set -eu
kubectl version -o json | jq -e '(.serverVersion.minor|capture("^[0-9]+")|.0) as $minor | .serverVersion.major == "1" and (($minor == "36") or ($minor == "37"))' >/dev/null
kubectl -n argocd get deploy argocd-application-controller -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}' | grep -E '[:@]v?3\.5\.0([@-]|$)'
export ARGO_NS=argocd
export APP='demo-app'         # 替换为你有权限的非生产 Application
export RES_NS='demo-system'
export RES_KIND='deployment'
export RES_NAME='demo-api'
```

检查 operation 是否空。不能覆盖另一个仍在执行的操作：

```bash
kubectl -n "$ARGO_NS" get application "$APP" -o json |
  jq '{operation:.operation,currentPhase:.status.operationState.phase,currentMessage:.status.operationState.message,currentRevision:.status.operationState.syncResult.revision}'
```

**预期输出：**`.operation` 通常为 `null`。若为非空或 `currentPhase == "Running"`，停止实验，等待现有操作结束。

### 提交一次 dry-run manual operation

```bash
payload=$(jq -cn --arg user "${USER:-wsl-lab}" '{
  operation: {
    initiatedBy: {username: $user, automated: false},
    sync: {
      prune: false,
      dryRun: true,
      syncOptions: [
        "ServerSideApply=true",
        "SkipDryRunOnMissingResource=true",
        "RespectIgnoreDifferences=true"
      ]
    },
    retry: {
      limit: 2,
      backoff: {
        duration: "5s",
        factor: 2,
        maxDuration: "1m"
      }
    }
  }
}')
kubectl -n "$ARGO_NS" patch application "$APP" --type merge -p "$payload"
```

**预期输出：**`application.argoproj.io/... patched`。该结构直接来自 v3.5.0 类型，不依赖某个 CLI 版本。若 CRD 拒绝，先保存报错并用实际 OpenAPI 核实，标记“需验证”。

### 观察状态和恢复 SSA 证据

```bash
for i in $(seq 1 60); do
  row=$(kubectl -n "$ARGO_NS" get application "$APP" -o json)
  phase=$(jq -r '.status.operationState.phase // "Waiting"' <<<"$row")
  printf '%s %s\n' "$(date -u +%FT%TZ)" "$phase"
  case "$phase" in Succeeded|Failed|Error) break;; esac
  sleep 2
done
kubectl -n "$ARGO_NS" get application "$APP" -o json |
  jq '{phase:.status.operationState.phase,message:.status.operationState.message,startedAt:.status.operationState.startedAt,finishedAt:.status.operationState.finishedAt,retryCount:.status.operationState.retryCount,resources:.status.operationState.syncResult.resources}'
```

**预期输出：**phase 最终为 `Succeeded`、`Failed` 或 `Error`，并带对应 message。dry-run Succeeded 证明生成/校验路径可走，不证明一次真实 sync 已改变 live state。

检查已有对象的 SSA manager（若该 app 以前真实执行过 SSA）：

```bash
kubectl -n "$RES_NS" get "$RES_KIND" "$RES_NAME" -o json |
  jq '.metadata.managedFields[]? | {manager,operation,subresource,fieldsType}'
```

**预期输出：**通常能看到 `manager: argocd-controller` 的 `operation: Apply`，另有 kube-controller-manager 的 Update；manager 名称或版本若不同，需要按实际 controller 配置验证。只做 dry-run 不应产生新的 managedFields 所有权，这是正常结果，不是选项失效。

### 清理

```bash
state=$(kubectl -n "$ARGO_NS" get application "$APP" -o json)
phase=$(jq -r '.status.operationState.phase // ""' <<<"$state")
if [ "$(jq -r '.operation != null' <<<"$state")" = true ] &&
   [ "$phase" != Running ] && [ "$phase" != Terminating ]; then
  kubectl -n "$ARGO_NS" patch application "$APP" --type json \
    -p='[{"op":"remove","path":"/operation"}]'
else
  printf '未删除 operation；当前 phase=%s\n' "${phase:-unknown}"
fi
unset ARGO_NS APP RES_NS RES_KIND RES_NAME payload row phase state
```

仅在 operation 不是 Running/Terminating 时移除；若阶段仍在运行，保留请求并等待。不要删除 `.status.operationState`，那是排障与审计证据。

## 常见误区与排障

| 现象 | 先取证据 | 判断与恢复 | 不应采取的动作 |
|---|---|---|---|
| `.operation` 已存在 | `.status.operationState.phase`、startedAt、initiatedBy | 等待或终止当前操作；phase Running 时不要提交第二个 merge | 不覆盖正在运行的 operation |
| phase=Failed/Error | operationState.message、syncResult.resources、事件、controller 日志 | 区分 admission、hook、CRD 时序、权限与 API 超时，再决定 retry/修 Git | 不靠无限 `limit` 掩盖永久错误 |
| CRD 与 CR 同批失败 | 具体资源的 result、dry-run 信息、wave | 可谨慎用 SkipDryRun 解决缺 API 时序，真实 apply 仍可能失败 | 不把选项理解为关闭 admission |
| SSA ownership conflict | live 对象 `managedFields[].manager/fieldsV1`、Git 字段 | 先协调字段所有者；恢复 Git/控制器契约后再同步 | 不清空 managedFields 或盲目删对象 |
| ignore 只在 diff 生效 | live 是否已存在、`RespectIgnoreDifferences`、ignored path | 新建资源不会使用 ignore 预处理；既有资源才可延伸到同步 | 不期待该选项保护创建字段 |
| retry 后结果未“回滚” | 已完成资源列表、live state、operation 前后 revision | 重试是重新同步且无跨资源事务；人工修复后保留已写入证据 | 不把前一波删除或伪造 Succeeded |

所有恢复都应先固定或暂停自动化，记录 `operationState`，再修正来源或权限；最后重新 dry-run，才允许真实写入。

## 自测题

1. 手工 operation 已被 controller 接走后，主要应在哪里读运行中的 phase？

<details markdown="1">
<summary>答案</summary>
读 `.status.operationState.phase`；`.operation` 表达请求，controller 还会在 operationState 保存请求副本和运行结果。
</details>

2. 为什么 `RespectIgnoreDifferences=true` 不能保证新建 Deployment 忽略 `/spec/replicas`？

<details markdown="1">
<summary>答案</summary>
该选项只对已经有 live state 的资源在同步阶段预处理 desired；创建资源时没有 live state，desired 会按原样应用。
</details>

3. `retry.limit: 0`、`-1`、`5` 分别代表什么？

<details markdown="1">
<summary>答案</summary>
0 表示不重试，-1 表示无限重试，5 表示最多五次重试；它们是 operation 重试次数，不是资源对象数量。
</details>

4. dry-run 显示 Succeeded，managedFields 为什么可能没有 argocd-controller？

<details markdown="1">
<summary>答案</summary>
dry-run 不持久化所有权，只有真实 SSA 写入才会留下 Apply manager。还应区分该对象是否曾由 Argo CD SSA 管理以及部署版本的 manager 配置。
</details>

## 延伸阅读与参考资料

- [Sync Options（Argo CD v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/sync-options.md)：ServerSideApply、dry-run、ignoreDifferences 与 CreateNamespace。
- [Automated Sync Policy（v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/auto_sync.md)：auto-sync、self-heal、retry 的约束与 backoff 示例。
- [Sync Phases and Waves（v3.5.0 固定文档）](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/sync-waves.md)：phase、wave、hook 顺序。
- [pkg/apis/application/v1alpha1/types.go（v3.5.0 源码）](https://github.com/argoproj/argo-cd/blob/v3.5.0/pkg/apis/application/v1alpha1/types.go)：Operation、SyncOperation、OperationState、RetryStrategy、Backoff 的 JSON 字段。
- [controller/appcontroller.go（v3.5.0 源码）](https://github.com/argoproj/argo-cd/blob/v3.5.0/controller/appcontroller.go)：请求处理、状态回写、retry 和 automated operation 的实现入口。
- [Kubernetes Server-Side Apply 官方说明](https://kubernetes.io/docs/reference/using-api/server-side-apply/)：field manager、ownership、冲突与 dry-run 的 Kubernetes 1.36/1.37 语义背景；最终行为仍以当前 API Server 为准。

## 下一篇预告

下一篇进入规模与 ApplicationSet：区分 controller 分片、manifest 并发、repo-server 扩展与 generator 的职责，重点说明大规模场景为何仍要从单个 Application 的证据链出发。
