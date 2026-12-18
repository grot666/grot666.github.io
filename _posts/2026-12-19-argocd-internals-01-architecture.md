---
layout: post
title: "Argo CD 内部原理 · 第1篇：组件模型与一次调谐的数据路径"
date: 2026-12-19
author: yucheng YAN
tags: ["Argo CD", "GitOps", "Kubernetes", "architecture"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 1
description: "沿 Git revision 追踪 Argo CD 的 desired、live、diff 与 status 数据路径，并用 kind 验证组件职责。"
---

## 学习目标

- 画出 API Server、repo-server、application-controller、Redis/集群缓存与目标 API Server 的数据路径。
- 对一个 `Application`，指出 Git revision、desired manifests、live objects、diff 和 status 各来自哪里。
- 用 Argo CD status JSON 解释 `OutOfSync`、`Synced`、`Healthy`、`ComparisonError` 的不同含义。
- 在 Kubernetes 1.36 kind 集群中定位一次调谐，记录 resolved revision、资源级状态和控制器日志。

## 前置知识

需要理解 Kubernetes 声明式对象、API list/watch、Controller reconcile，以及 Helm/Kustomize 只负责生成资源清单。本文以 **Argo CD v3.5.0** 实现为基准，实验固定 Kubernetes 1.36.4；该系列同时覆盖 1.36/1.37，若部署版本不同，先运行：

```bash
argocd version --client
kubectl version --client
kubectl -n argocd get deploy -o jsonpath='{range .items[*]}{.metadata.name}{"="}{.spec.template.spec.containers[0].image}{"\n"}{end}'
```

## 引子

Argo CD 的“Synced”不是 `kubectl apply` 的返回值。控制器先从 Git 得到“应该是什么”，再从目标集群得到“现在是什么”，比较后才写出 status；只有纠正漂移的同步阶段才真正调用目标 API 写入。把五个阶段压缩成一个绿色图标，会让仓库、模板、网络、RBAC 和真实对象故障全部混成一句“状态不对”。

## 正文

### 组件图：控制、生成、读取各走一条线

官方 v3.5 架构把职责明确分开：API Server 提供 UI/CLI/gRPC/REST、管理 Application/仓库/集群并执行 Argo RBAC；repo-server 读取仓库并生成 Kubernetes manifests；application-controller 持续比较 desired 与 live，并可采取纠正动作。Redis 承载可重建的共享缓存，不是 Git 或 Kubernetes 对象的权威来源。[Argo CD v3.5 官方架构](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/architecture/)

```mermaid
flowchart LR
  UI[用户 / CI / webhook] --> API[API Server]
  G[Git revision] --> REPO[repo-server]
  APP[Application] --> REPO
  APP --> CTRL[application-controller]
  REPO -->|desired manifests| CTRL
  CTRL <-->|list / watch / write| KAPI[目标 Kubernetes API]
  CTRL <--> CACHE[(cluster cache / Redis)]
  CTRL -->|diff + health| STATUS[Application status]
  API --> STATUS
```

数据平面上有一条**源到控制器**的路径和一条**控制器到目标 API**的路径。能打开 Argo CD UI，只证明第一类控制面入口可用；不能证明 repo-server 能取仓，controller 能连接目标 API，或其 ServiceAccount 有写权限。反之，repository Secret 有效也不能证明目标集群可达。

可以把一次调谐写成编号序列：① controller 读取 Application spec；② repo-server 按 revision 读 source 并生成对象；③ controller 从 cluster cache 取目标对象；④ normalization 与 diff 产生逐资源状态；⑤ health 读取 live 条件；⑥ controller 更新 Application status；⑦只有 policy 或请求要求纠正时才进入 Kubernetes 写入。前六步用于建立事实，写入不是状态读取的必经步骤。这个顺序也解释为何网页刷新可能仍呈现旧结果：UI 读取的是已持久化 status，而不是替 controller 同步执行所有步骤。

组件之间传递的也不是同一种数据。Application 是控制声明；repo-server 回复的是 Kubernetes 对象；cluster cache 回复的是目标对象快照；status 是评估结果；日志是过程证据。把它们都叫“YAML”会掩盖类型和权威来源。观察一次具体变化时，应同时记录请求侧时间、resolved revision、`reconciledAt` 和目标对象 `resourceVersion`，但不要要求这些时间戳完全相等；不同进程和 watch 队列允许合理延迟。可复现性来自可识别的输入与顺序，不来自所有屏幕数字同时刷新。

### 从 revision 到 desired

`Application.spec.source` 描述仓库、revision、path 和模板参数。若 revision 是分支，它先解析为当时的提交；若是固定提交，输入更容易复现。repo-server 的固定 v3.5.0 入口位于 [`repository.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/reposerver/repository/repository.go)：它读取仓库、识别清单工具并返回 unstructured 对象。生成结果称为 **desired manifests**。它不等于仓库目录里的原始文件，也不等于已经写入集群的对象。

Desired 是以下输入的函数：提交内容、`source.path`、Helm/Kustomize 参数、插件/环境以及启用的配置。远端 values、动态 `lookup` 或不确定工具会破坏可重复性；先核对 `status.sync.revision` 与 `status.sourceType`，不要只清 Redis。缓存最多消除重复读取或生成，不能改变权威源。

一次调谐可把这一步想成“索引”：输入是 revision 与渲染参数，输出是带 group/kind/namespace/name 的对象集合。分支名只是移动指针，不能作为永久证据；标签是否移动也取决于仓库策略。教程应记录提交哈希，并在 Application status 中再次读取 resolved revision，证明 controller 使用的不是另一时刻的分支头。若仓库内容不变但 values 文件位置变更、Helm releaseName 改变，生成对象身份仍会改变，此时仅看到相同 revision 也不足以说明输入完全相同。

多源 Application 更需要逐条核对。每个 source 可能各有 revision、参数和生成器，repo-server 的工作结果最终合并为本次 desired 集合；排障时不能只截取一个仓库的提交。一个源成功而另一个源认证失败，顶层结果仍不是可相信的完整 desired。对于目录源，还要注意目标路径的递归边界、被过滤文件和 YAML 文档数量；记录“生成了多少个对象”比复制 UI 中一段渲染内容更适合作为证据。

### 从目标 API 到 live

application-controller 使用 GitOps Engine 的 cluster cache 做 list/watch：首次 list 建立快照，后续 watch 增量更新；缓存不足时，controller 仍以目标 API 为最终权威，而不是让旧缓存永久冒充事实。v3.5.0 的实现可从 [`controller/cache/cache.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/controller/cache/cache.go) 固定定位。目标集群的 RBAC、API discovery、网络和 watch 中断，都会让对应 Application 给出 condition 或比较错误；它们不是 source rendering 问题。

**live state** 是目标 API 中已存在对象的规范化快照。资源跟踪信息帮助 controller 找到属于该 Application 的对象；即使 desired 引入一个新 Deployment，live 侧也可能只是“不存在”。控制器必须组合 group、kind、namespace、name，而不能按 YAML 行号配对。

读取 live 时的“缺失”要分两类：对象确实未创建，或 controller 尚未有权限、发现能力和稳定 watch 来观察对象。前者可以进入正常的 OutOfSync，后者应表现为 condition/error；不能用资源列表为空直接证明目标集群为空。命名空间删除中、CRD 尚未建立、资源 API 短暂不可用，也会改变观察结果。因此比较日志要同时记录目标 server、应用 namespace、目标资源的 API group/version 及失败状态码，才能区分业务缺对象与读取失败。

同名对象也不是天然属于同一 Application。资源跟踪机制、标签/注解和 managed namespace 决定所有权，destination server 只决定向哪个 API 建立连接。若其他系统在同一 identity 上修改对象，live 会改变，但 Git 中 desired 不会变；diff 揭示的是这次漂移，而非“Git 被未知地改写”。删除 desired 后，是否 prune 又是同步策略问题，不应在只做 compare 的阶段假定资源已经消失。

### diff 与 status：同一过程，两个产物

[`controller/state.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/controller/state.go) 将 manifest generation 和 live collection 放入一次比较。GitOps Engine 进行规范化后比较 Kubernetes 对象，而不是比较两段 YAML 文本。因此字段顺序、某些服务器字段或配置的 ignore 规则不应直接当作漂移。

- `desired`：repo-server 对选定 revision 的渲染结果。
- `live`：cluster cache 从目标 API 收集的当前对象。
- `diff`：规范化后的对象差异；“OutOfSync”是比较结论。
- `health`：根据资源类型和 live condition 计算的运行健康度。
- `status`：`sync.status`、`health.status`、`reconciledAt`、conditions、逐资源结果的持久化报告。

`Synced` 不代表 `Healthy`；删除条件触发的同步和运行中探针失败也是不同问题。若 `status.conditions` 含 `ComparisonError`，优先找 revision、渲染、缓存或 API 读取错误，不能把它解释为“两个对象不相等”。`Unknown` 同样表示尚无可信比较结论。

读取 status 时可按新鲜度、比较结论、运行结论三个维度排序。`reconciledAt` 与 resolved revision 回答“controller 最近用了什么”；`sync.status` 回答“desired 与 live 是否一致”；`health.status` 回答 live 对象是否达到类型特定条件；`status.resources` 再把结论落实到对象。一个新提交生成相同 manifests 时，revision 可能更新而 sync 仍是 Synced；反过来，sync 为 Synced、health 为 Degraded 是配置一致但运行失败。比较时间未刷新而 health 仍为旧值，则先检查 controller 队列、仓库访问和目标 watch，不应仅以页面上的颜色判定当前状态。

同步写入是后半段。本文只引入 Application 的 `.operation`：它是一次明确同步请求的输入，controller 会把执行事实写进 `.status.operationState`。何时创建、重试、终止以及 sync option 如何影响资源属于后续主题，本文不把比较误写成同步。

### 缓存不是旁路真相

Redis 与进程内 cluster cache 是性能和共享状态机制，不替代目标 API 的资源版本。排错顺序应是：确认 revision → 确认 desired 数量与 sourceType → 确认 live 查询和权限 → 查看 diff → 再判断是否进入同步。若 controller 重启或缓存重建，暂时变慢是可预期的；Git 缺页与 Kubernetes 403 却不会因重启消失。

事件发生时应保存四类证据：Application spec 的源和 destination、status 的 resolved revision/condition、repo-server 或 controller 的有限时间日志、目标 `kubectl get` 的原始对象。只截取截图会丢失 API group、时间戳和身份。对每类证据分别写下“输入/输出/组件/权威来源”，例如 Git 是 desired 的权威来源，目标 API 是 live 的权威来源，Application status 是 controller 的报告而非第三份对象数据库。这样一次问题至少能落在生成前、生成后、live 读取或写入后的某个边界。

## 动手实验

实验只在 WSL 的 Docker 网络中运行。准备固定工具和 Kubernetes 1.36.4 kind 集群：

```bash
set -euo pipefail
LAB="$HOME/argocd-architecture-lab"
mkdir -p "$LAB/bin"
cd "$LAB"
base=https://dl.k8s.io/release/v1.36.4/bin/linux/amd64
curl -fsSLo bin/kubectl "$base/kubectl"
curl -fsSLo bin/kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
curl -fsSLo bin/argocd https://github.com/argoproj/argo-cd/releases/download/v3.5.0/argocd-linux-amd64
chmod +x bin/*
export PATH="$LAB/bin:$PATH"
kind create cluster --name argocd-architecture --image kindest/node:v1.36.4
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server deployment/argocd-repo-server deployment/argocd-applicationset-controller --timeout=300s
kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=300s
kubectl get nodes -o wide
```

创建一个固定提交、自动同步到同一集群的 Application：

```bash
cat > guestbook.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: architecture-guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: 8088f4c0d970abb09e250248cc97e35623447cb5
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook-lab
  syncPolicy:
    automated: {}
    syncOptions:
    - CreateNamespace=true
EOF
kubectl apply -f guestbook.yaml
kubectl -n argocd wait --for=jsonpath='{.status.sync.status}'=Synced application/architecture-guestbook --timeout=300s
kubectl -n argocd get app architecture-guestbook \
  -o jsonpath='revision={.status.sync.revision}{"\n"}sync={.status.sync.status}{"\n"}health={.status.health.status}{"\n"}'
kubectl -n argocd get app architecture-guestbook \
  -o jsonpath='{range .status.resources[*]}{.kind}/{.name}: sync={.status} health={.health.status}{"\n"}{end}'
kubectl --context kind-argocd-architecture -n guestbook-lab get deploy,svc
kubectl -n argocd logs deploy/argocd-application-controller --since=5m | grep -E 'architecture-guestbook|Reconciliation' | tail -20
```

**预期输出要点**：revision 恰为 `8088f4c0d970abb09e250248cc97e35623447cb5`，Application 为 `sync=Synced`、`health=Healthy`；资源列表出现目标集群实际存在的 Deployment/Service，日志出现该 Application 的 comparison/reconciliation。名称或日志句法可能随 patch 变化，失败时运行 `kubectl -n argocd describe application architecture-guestbook`。

**清理**：

```bash
kind delete cluster --name argocd-architecture
cd "$HOME"
rm -rf "$LAB"
```

## 常见误区与排障

| 误区或现象 | 更准确的判断 | 验证/处理命令 |
|---|---|---|
| UI 可见即 controller 正常 | API Server 和 controller 是不同进程 | `kubectl -n argocd get pod; kubectl -n argocd logs statefulset/argocd-application-controller --tail=100` |
| Git 已改仍 Synced | 可能是 revision 未解析或 controller 尚未 reconcile | `kubectl -n argocd get app X -o jsonpath='{.status.sync.revision} {.status.reconciledAt}'` |
| ComparisonError 就是 drift | 比较未形成结论 | `kubectl -n argocd get app X -o jsonpath='{range .status.conditions[*]}{.type}: {.message}{"\n"}{end}'` |
| OutOfSync 可直接判定资源坏了 | 它只描述 desired/live 差异 | `kubectl -n argocd get app X -o jsonpath='{range .status.resources[*]}{.kind}/{.name} {.status} {.health.status}{"\n"}{end}'` |
| 删除 Redis 能解决所有问题 | Git、RBAC、API 和渲染错误不会被缓存重建修复 | 保留日志，先重跑 `kubectl ... describe app`，然后再决定刷新缓存 |

## 自测题

1. repo-server 返回 desired 后，哪个组件最常拥有 live list/watch 与比较责任？
<details markdown="1">
<summary>答案</summary>application-controller；repo-server 不负责写入目标集群。</details>

2. `Synced` 与 `Healthy` 是否能互相推出？
<details markdown="1">
<summary>答案</summary>不能。前者是 desired/live 比较结果，后者是 live 资源运行状态。</details>

3. Application 指向分支时，如何避免“同样配置得到不同实验结果”？
<details markdown="1">
<summary>答案</summary>记录并固定 resolved commit SHA，同时固定工具版本与渲染参数。</details>

4. controller 缓存为空时，是否可把空列表当作所有目标资源已删除？
<details markdown="1">
<summary>答案</summary>不可以。先确认首次 list/discovery/watch 是否成功以及权限/网络错误。</details>

## 延伸阅读与参考资料

以下均为撰写时实际打开的官方或固定源码参考：

- [Argo CD v3.5：架构总览](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/architecture/)
- [Argo CD v3.5：声明式 Application](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/#applications)
- [v3.5.0 repo-server `repository.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/reposerver/repository/repository.go)
- [v3.5.0 controller `cache.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/controller/cache/cache.go)
- [v3.5.0 controller `state.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/controller/state.go)
- [kind 官方 Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)

## 下一篇预告

下一篇从“管理集群”走到“外部目标集群”：解构 cluster Secret、CA/server/TLS SNI、ServiceAccount bearer token 和 Kubernetes RBAC，并用两个不同版本的 kind 集群复现可达、可信、认证和授权四层检查。