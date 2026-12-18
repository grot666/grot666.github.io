---
layout: post
title: "Argo CD 内部原理 · 第4篇：repo-server 与清单生成"
date: 2026-12-22
author: yucheng YAN
tags: ["Argo CD", "repo-server", "Helm", "Kustomize", "argocd-internals"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 4
description: "拆解 directory、Helm、Kustomize 的生成边界，解释 Capabilities、lookup、三路合并、transformer 和 monorepo 刷新条件。"
---

## 学习目标

- 能说明 repo-server 接收的 revision/path/参数与返回的对象列表，而不是部署结果。
- 能比较 directory、Helm `template`、Kustomize `build` 的输入、失败点和确定性边界。
- 能解释 Helm Capabilities 与 `lookup` 为什么分别是离线能力声明和空集群查询。
- 能把 Helm 三方合并、Argo diff/apply 和 Kustomize transformer 顺序放在正确阶段。
- 能为 cluster-scoped 资源、monorepo 路径和 `manifest-generate-paths` 做可重复验证。

## 前置知识

你应理解 Application `source`、Git revision、namespaced/cluster-scoped 资源与 Kubernetes 默认 namespace；也应读过前一篇的四层治理边界。基准是固定标签 Argo CD v3.5.0。官方 v3.5 测试矩阵包含 Kubernetes v1.33—v1.36；v1.37 **需验证**，方法是先检查该 v3.5.x 补丁的同标签测试矩阵，再在 v1.37 上分别验证 discovery、render、diff 和 apply。

## 引子

Git 仓库里的 YAML、Helm chart 和 Kustomize overlay 都没有自动变成 API 写入。repo-server 先把输入变成一组 Kubernetes 对象；controller 才拿这组对象与 live state 比较，并在同步时选择 applier。把“生成”与“应用”混为一谈，会导致两个典型错误：给模板加入 `lookup` 读取运行时对象，或把 Helm 的 release 三方合并拿来解释 Argo CD 的 apply。

## 正文

### 生成器只负责新的对象列表

```text
固定 revision + source.path/options
             │
             ├─ directory：解析 YAML/JSON
             ├─ Helm：helm template
             └─ Kustomize：kustomize build
             ▼
repo-server 返回 desired manifests
             │
             ▼
controller diff(live, desired) → sync/applier → 目标 API
```

directory 默认只读 source path 根目录的 YAML/JSON，`recurse` 才递归，include/exclude 决定文件集合；它只支持普通清单，不替你执行 chart 或 Kustomization。Helm 路径执行 `helm template`，不创建 Helm release Secret，也不会暴露 `helm ls` 可见的 release。Kustomize 路径执行构建管线并返回最终对象。三者成功都只证明“该 revision 能被当前工具渲染”，不证明 GVK 已存在、admission 允许或控制器有权限写入。

排障应固定四个输入：仓库 URL、resolved revision、source path、生成参数（values、parameters、Kustomize options）。随后先从 API 取生成清单，才对 live diff 发问。只看 OutOfSync，无法区分模板输出变了、缓存未刷新、normalize 或 ignore 配置不一致，以及 apply 尚未完成。

### Helm：Capabilities 是输入，lookup 不是实时事实

v3.5.x 源码 `reposerver/repository/repository.go` 取得目标集群信息并交给 Helm 渲染；`util/helm/cmd.go` 把 `--kube-version` 和 `--api-versions` 传给 `helm template`。所以 `.Capabilities.KubeVersion` 反映请求中提供的 Kubernetes 版本，`.Capabilities.APIVersions` 是当前生成请求得到的 API 版本集合，不是模板任意读取集群的能力。

`lookup` 在 Argo CD 的 client-side `helm template` 路径通常返回空结果，不能靠它读取现有 Secret、Ingress 或 CRD。把运行时事实作为显式 values、单独的生成输入或 controller/CRD 配置；不要把 `lookup` 当作查询接口。若 chart 必须发现远端资源，应先明确一个不经过纯渲染的替代设计，并测试冷启动、空集群与重复 render 的一致性。

{% raw %}
```gotemplate
data:
  version: {{ .Capabilities.KubeVersion.GitVersion | quote }}
  found: {{ if (lookup "v1" "Secret" "demo" "existing") }}"YES"{{ else }}"NO"{{ end }}
```
{% endraw %}

### 三方合并语境：旧 release、live 与 new chart 不是 Argo 的输入

Helm CLI `upgrade` 的三方合并通常理解旧 release、live object、new chart。Argo CD 生成阶段只有 revision、source 参数与渲染能力；它不读取 Helm release Secret。进入同步阶段后，GitOps Engine/所选 applier 才面对 desired 与 live（以及客户端 apply 的 last-applied 或 SSA managed fields 等上下文）。因此不能把“Helm 三方合并决定这段字段保留”直接套到 Argo。

可操作的判断方法是看 `Application.spec.syncPolicy.syncOptions`：普通 apply、ServerSideApply 或其他策略由该控制路径确定；不同字段管理者和 validate 机制会改变冲突语义。**需验证**具体补丁对 managedFields、迁移前 Helm release 的处理方式，方法是用固定 v3.5.x 构建镜像执行一次“手工修改 live 字段 → dry sync →真实 sync”，并保存 diff、operation state 和 API Server 返回，而不是只看 `helm template`。

迁移 Helm 管理应用时，应特别处理 chart hooks、release Secret、手工字段和 annotation。旧 release 中有历史不代表 Argo controller 会消费它；保持 release 与 Argo 同时可写同一对象，反而容易产生持续 OutOfSync。

### Kustomize：理解管线，不依赖键的书写顺序

`resources`/`bases` 先累积对象，patch、namePrefix、namespace、images、replicas 等再作为构建管线处理。它们不是从 `kustomization.yaml` 第一行到最后一行的脚本。patch 应针对 transformer 管线可识别的目标；例如 patch 的目标通常按变换前的资源身份识别，之后 namePrefix 再产出最终名称。引用 name、label selector 的 nameReference/selector transformer 也可能联动更新其他字段。

最可靠的办法不是背顺序，而是每次用与 repo-server 相同的 Kustomize 版本执行 `kustomize build`，检查最终 group/kind/name/namespace。远程 base、远程 component 和构建版本都会影响结果；只提交 overlay，而不固定被引用资源版本，会破坏可重现性。若 patch 报找不到目标，先输出未打 patch 的资源名与 transformer 后的名字，再决定 patch target，而不是交换 YAML 键顺序碰运气。

### namespace：destination 是默认值，不是统一覆盖

`Application.spec.destination.namespace` 给没有 namespace 的命名空间对象一个落点；对象在清单里明确写了 namespace 时，应按该对象与 Project 约束处理。Namespace、ClusterRole、CustomResourceDefinition 等 cluster-scoped 资源没有命名空间，Kustomize 的 namespace transformer 不应给它们创建业务 namespace。若手写错误的 `metadata.namespace`，应在生成阶段直接修复，不能让 apply 靠删除该字段来碰巧成功。

Project 对 cluster-scoped 资源和 destination namespace 的限制仍在渲染后生效；repo-server 本身不判断一个 ClusterRole 是否允许同步。debug 时分别读取生成结果中的 GVK、Kubernetes discovery 显示的 scope、AppProject gate 和目标 API 错误。

### monorepo 与 manifest-generate-paths

Argo CD 默认轮询仓库；Webhook 可减少延迟，但 monorepo 中一个 commit 可能包含很多无关应用。Application 注解 `argocd.argoproj.io/manifest-generate-paths` 可以声明“哪些相对路径能影响生成”，使 webhook 过滤相关变更。它是刷新优化，不改变渲染权限，也不替 `source.path` 决定文件集合。

必须从生成输入反推路径：Chart、`values.yaml`、Chart dependency、Kustomize base/components、远程或共享配置、插件输入都可能改变输出。以仓库根为基准记录这些路径，并做两次负例测试：只改应用外文件不刷新，只改共享 values 必须刷新。使用固定 commit SHA 时，路径判断之外还能复现同一 revision；不同工具二进制版本则仍可能改变输出。

### 如何建立一次“可归因”的生成结果

生成排障最重要的是保留不可歧义的输入与输出。输入至少包括 resolved commit SHA、source path、所有 Helm values 来源、Kustomize 的引用层级，以及 repo-server 镜像中工具版本；输出则保存纯净对象列表，而不是包含 UI 颜色和业务日志的截图。若输出含 Secret，应先脱敏，或只保留对象名、GVK、namespace 与字段指纹，避免把运行时数据带入工单。随后把同一输入在 repo-server 容器、开发机和 CI 中分别渲染，比较对象规范化后的 YAML；只比较文件行数可能误把排序、空字段和多文档边界当成错误。

“渲染器自动检测”也不应该成为隐式约定。一个目录同时包含 `Chart.yaml`、`kustomization.yaml` 和普通 manifest，可能触发不同工具选择或直接报错；最佳方式是在仓库布局和 Application source options 上让类型唯一。普通 directory 如需混合说明性 YAML，应使用显式 include/exclude，或在 v3.5 支持的文件指令处跳过非资源文件。构建时还要区分生成失败、对象解析失败和 API 校验失败：前者通常由工具与路径参数报错，第二类来自非法 multi-doc、GVK 或字段形状，第三类则是在输出已经得到后由 API Server 或 admission 给出。

多 source Application 会进一步放大输入边界。每个 source 的 revision、path、values 和生成结果都应单独识别，最终列表出现重复 GVK/name/namespace 时，不能指望后一个 source“覆盖”前一个。冲突对象应在生成阶段重新设计 ownership，例如拆分 source 或调整目标名；进入 apply 才去争夺同一个 Deployment，会让 OutOfSync 与同步顺序都难以稳定。Application spec 变更虽能改变生成参数，它仍属于控制对象，应受 AppProject 和 Argo RBAC 的治理，不能因为 source 数量多就绕过审查。

### 调试 namespace 时先看 REST scope

排查命名空间错误时，不要只 grep `metadata.namespace`。工具渲染后先通过 discovery 判断 GVK 是 namespaced 还是 cluster-scoped，再看对象是否缺省、显式设置或被错误设置。Namespaced 对象缺少 namespace 时通常落到 destination；ClusterRole、Namespace 与 CRD 的有效身份只依赖 name/group/kind。若 custom resource 的 CRD 尚未建立，discovery 可能暂时无法判断 scope，生成结果看起来正确也可能在 apply 阶段失败。这类顺序问题应通过 CRD 与 custom resource 的同步波次、依赖或先行安装设计解决，而不是在 chart 中动态 `lookup` 等待 CRD。

最后要把“生成优化”与“生成正确”分开。清除 repo-server cache、hard refresh 或 webhook 只能重新请求生成，不会修复确定性问题。如果相同 revision 在短时间内产生不同对象，应检查远程 base、可变 tag、时钟/随机函数、插件和外部值来源。缓存偶发命中正确结果只会掩盖问题，真正的验收条件是固定输入、固定工具版本、固定输出哈希以及目标集群版本能独立复现。

## 动手实验

下面用 Argo CD v3.5.0 自带的 repo-server 镜像工具，在 Kubernetes v1.36 kind 上同时检查 Helm 和 Kustomize；目录清单用 `kubectl --dry-run=client` 验证。先设置实验并等待 repo-server：

```bash
set -eu
LAB="$HOME/argocd-render-lab"
mkdir -p "$LAB/chart/templates" "$LAB/kustomize/base" "$LAB/kustomize/overlay" "$LAB/plain"
kind create cluster --name argocd-render --image kindest/node:v1.36.0
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-repo-server --timeout=180s
POD=$(kubectl -n argocd get pod -l app.kubernetes.io/name=argocd-repo-server -o jsonpath='{.items[0].metadata.name}')
```

准备 directory、Kustomize 与 Helm 输入。Helm 段包含 Liquid-like 模板，文章源文件已用 raw 包裹。

{% raw %}
```bash
cat > "$LAB/plain/configmap.yaml" <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata: {name: plain}
data: {mode: directory}
EOF
cat > "$LAB/kustomize/base/configmap.yaml" <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata: {name: settings}
data: {color: blue}
EOF
cat > "$LAB/kustomize/base/namespace.yaml" <<'EOF'
apiVersion: v1
kind: Namespace
metadata: {name: team-a}
EOF
cat > "$LAB/kustomize/base/kustomization.yaml" <<'EOF'
resources: [configmap.yaml, namespace.yaml]
EOF
cat > "$LAB/kustomize/overlay/kustomization.yaml" <<'EOF'
resources: [../base]
namespace: team-a
namePrefix: demo-
patches:
- target: {kind: ConfigMap, name: settings}
  patch: |-
    - op: replace
      path: /data/color
      value: green
EOF
cat > "$LAB/chart/Chart.yaml" <<'EOF'
apiVersion: v2
name: capabilities
version: 0.1.0
EOF
cat > "$LAB/chart/templates/configmap.yaml" <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata: {name: capabilities}
data:
  kube: {{ .Capabilities.KubeVersion.GitVersion | quote }}
  found: {{ if (lookup "v1" "Secret" "demo" "existing") }}"YES"{{ else }}"NO"{{ end }}
EOF
```
{% endraw %}

复制到 repo-server 容器并使用其固定二进制渲染：

```bash
kubectl -n argocd exec "$POD" -- sh -lc 'mkdir -p "$HOME/render-lab"'
kubectl -n argocd cp "$LAB/chart" "$POD:/home/argocd/render-lab/chart"
kubectl -n argocd cp "$LAB/kustomize" "$POD:/home/argocd/render-lab/kustomize"
kubectl apply --dry-run=client -f "$LAB/plain/configmap.yaml"
kubectl -n argocd exec "$POD" -- helm template capabilities \
  /home/argocd/render-lab/chart --kube-version v1.36.0
kubectl -n argocd exec "$POD" -- kustomize build \
  /home/argocd/render-lab/kustomize/overlay
```

**预期输出要点：** directory dry-run 输出包含 `configmap/plain created (dry run)`；Helm 输出 `kube: "v1.36.0"` 且 `found: "NO"`；Kustomize 输出 `name: demo-settings`、`namespace: team-a`、`color: green`，同时 Namespace `team-a` 没有 `metadata.namespace`。这证明 lookup 没读取 live Secret、patch 命中变换前的 `settings`，cluster-scoped 对象也未被强加 namespace。

若改用 v1.37，先将 kind node 与 `--kube-version` 改成实际发布标签；兼容性仍**需验证**，并应同时记录 Argo v3.5.x 的版本、Kustomize/Helm 输出版本和四项冒烟结果。

清理：

```bash
kind delete cluster --name argocd-render
rm -rf "$LAB"
```

## 常见误区与排障

- **误区：repo-server apply 了资源。** 它只生成；生成后查 live diff，再看 sync operation 和目标 API 错误。
- **误区：`lookup` 能读现存 Secret。** `helm template` 的离线渲染通常得到空结果；把运行时事实显式传入。
- **误区：Kustomize 按配置键顺序执行。** 观察最终 build，固定版本和目标身份；不要通过移动 YAML 键猜测。
- **误区：destination namespace 会写进 ClusterRole。** namespace 是 namespaced 对象默认落点，cluster-scoped 资源应无 namespace。
- **误区：注解可代替 monorepo 拆分治理。** `manifest-generate-paths` 只过滤 webhook 刷新，AppProject、Git revision 和完整依赖路径仍要检查。
- **误区：Helm history 等于 Argo apply 历史。** Argo 不因 chart 曾由 Helm 管理就自动继承三方合并语义。

## 自测题

<details markdown="1">
<summary>1. 为什么 Helm render 成功仍可能无法同步？</summary>
答案：渲染只产生对象；GVK discovery、schema、admission、Project gate、Kubernetes RBAC 和 applier 冲突都发生在后续阶段。
</details>

<details markdown="1">
<summary>2. <code>Capabilities</code> 与 <code>lookup</code> 有什么核心差别？</summary>
答案：Capabilities 是渲染请求传入的版本/API 能力集合；lookup 是模板查询函数，在 Argo 的 template 路径不能视为实时集群事实，通常为空。
</details>

<details markdown="1">
<summary>3. patch 在 namePrefix 前还是后命中资源名？</summary>
答案：应验证固定 Kustomize 版本的构建结果；常见 target 用变换前身份，如 settings，最终输出再得到 demo-settings。不能依据配置键位置推断。
</details>

<details markdown="1">
<summary>4. monorepo 的正确路径清单应包含什么？</summary>
答案：所有生成输入，而不只是 Application path：共享 values、base/component、依赖、版本锁文件及插件配置；同时用相关和无关变更做正负测试。
</details>

## 延伸阅读与参考资料

本文只列已打开的 Argo CD v3.5.0 固定标签官方文档与源码：

- [Architectural Overview](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/architecture.md)
- [Directory](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/directory.md)
- [Helm](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/helm.md)
- [Kustomize](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/kustomize.md)
- [Sync Options](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/sync-options.md)
- [Diffing Customization](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/diffing.md)
- [Webhook Configuration](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/webhook.md)
- [repository.go](https://github.com/argoproj/argo-cd/blob/v3.5.0/reposerver/repository/repository.go)、[Helm cmd.go](https://github.com/argoproj/argo-cd/blob/v3.5.0/util/helm/cmd.go)、[Kustomize source](https://github.com/argoproj/argo-cd/blob/v3.5.0/util/kustomize/kustomize.go)
- [tested Kubernetes versions](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/tested-kubernetes-versions.md)

## 下一篇预告

下一篇从“生成完成”继续追到 comparison cache、diff normalization、health assessment 与 resource tree，回答为什么清单相同不等于 UI 已经 Synced/Healthy。