---
layout: post
title: "Argo CD 内部原理 · 第3篇：治理边界、RBAC 与多实例"
date: 2026-12-21
author: yucheng YAN
tags: ["Argo CD", "AppProject", "RBAC", "governance", "argocd-internals"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 3
description: "把 AppProject、Argo CD RBAC、Kubernetes RBAC、仓库凭据、跨命名空间 Application 与多实例归属拆成可验证的独立边界。"
---

## 学习目标

- 能说明一次同步至少经过用户入口、AppProject、仓库连接和目标集群授权四道门。
- 能区分 Argo CD RBAC 的 API 动作与 Kubernetes RBAC 的 verb/resource。
- 能配置项目级仓库、全局仓库及 `repo-creds` 模板，并判断它们不等同于授权。
- 能同时满足 apps-in-any-namespace 的全局配置、`sourceNamespaces` 与 RBAC 三层条件。
- 能为共享目标集群的多个 Argo CD 实例设计资源跟踪和安装边界。

## 前置知识

你应读过本系列前两篇，理解 Application 是控制对象、repo-server 生成期望对象、application-controller 对比并同步对象；也应知道 Kubernetes 的 subject、Role、RoleBinding 与 namespaced/cluster-scoped 资源。本文只讨论 Argo CD v3.5.x：官方测试矩阵列出 v3.5 对 Kubernetes v1.33—v1.36；Kubernetes v1.37 是否进入该补丁线支持范围属于**需验证**，验证方法是打开实际 v3.5.x 的安装文档测试矩阵，并在 v1.37 上分别做 API、repo、比较和同步冒烟测试。

## 引子

三个人各自说“Argo CD 没权限”，可能描述三个完全不同的问题：alice 不能点击 Sync，Application 引用了项目不准许的仓库，或控制器使用的 ServiceAccount 无法在目标集群创建 Deployment。若用同一个 `*` 去“修复”，就会把控制面权限、内容围栏和数据面权限绑成一条绳。治理的第一步不是扩大权限，而是让错误在正确的一层出现。

## 正文

### 先画出四道门

```text
用户/CI
  │ Argo CD RBAC：可否 get / sync / create Application？
  ▼
API Server
  │ AppProject：source、destination、resource kind 是否允许？
  ▼
repo-server
  │ repository / repo-creds：能否凭证连接并读取仓库？
  ▼
application-controller
  │ Kubernetes RBAC：控制器身份能否 list/watch/create/patch？
  ▼
目标 Kubernetes API
```

Argo CD RBAC 保护 Argo CD API 资源，策略主体可以来自本地用户或外部身份，典型对象是 `<project>/<application>`；它不是目标集群授权。Kubernetes RBAC 只看 API 请求的用户或 ServiceAccount、verb 与 group/resource，完全不知道 Argo CD 的 `applications sync` 动作。因此 Argo API 返回 `PermissionDenied`、项目校验提示禁止 source/destination、目标 API 返回 `Forbidden`，应分别处理。

Casbin 策略由 `argocd-rbac-cm` 提供；deny 规则命中后胜过 allow。企业默认策略还应遵守最小权限。排障时不要从现象反推权限，而应先用 `argocd admin settings rbac can` 对纯策略做否定/肯定测试，再对真实 API 做一次最小请求。前者排除 Casbin 拼写与对象格式，后者验证服务端加载的组映射、默认策略和当前配置。

### AppProject 是内容闸门，不是用户菜单

`AppProject.spec.sourceRepos` 限制可引用仓库；`destinations` 限制目标 server/name 与 namespace；`clusterResourceWhitelist`/黑名单限制集群资源，项目的命名空间资源规则限制更细的 group/kind/namespace 范围。只有这些条件与最终渲染对象共同通过，Application 才能进入同步路径。

这意味着“主体拥有 sync”只回答第一问：“主体可发起这个动作吗？”它不会把不在 `sourceRepos` 的仓库变合法，也不会允许向目标集群删除 ClusterRole。反过来，把仓库放进 `sourceRepos` 也没有授予任何用户 UI/CLI 权限。Project gate 和主体授权必须分别审查，尤其禁止团队项目管理 Argo CD 自身的控制面 namespace。正向成功不能证明围栏有效，至少还要对越仓库、越集群、越资源三项做拒绝测试。

### repository、repo-creds 与“谁能登录”

带 `argocd.argoproj.io/secret-type: repository` 的 Secret 描述一个确定仓库；可附带 `project` 字段，将连接记录限定在项目。带 `repo-creds` 的 Secret 是 URL 前缀模板：Argo CD 以最长匹配前缀补充连接字段。若 repository 已给出字段，凭据模板的作用是补齐而非覆盖显式值。

可以用三句话记忆：`repo-creds` 决定“可用哪张钥匙”；repository/project 决定“这把钥匙关联哪个确定仓库/项目”；`AppProject.sourceRepos` 决定“这把钥匙对应的门能不能被应用走”。SSH key、HTTPS token 或代理配置应只存在于 Secret，不应放进 RBAC policy。轮换 token 后还要检查 project-scoped 与全局 repository 的优先级，避免某个旧的显式凭据继续被选中。

下面这类清单是连接配置，不是授权策略；示例密码只是占位符：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: payments-repository
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  url: https://git.example.invalid/teams/payments.git
  project: payments
  username: robot
  password: replace-me
```

### apps-in-any-namespace 是三重门

Application 通常放在 Argo CD 控制面 namespace。启用跨 namespace 后，控制器、API Server 的 Application namespace 列表必须包含团队 namespace；相关 AppProject 的 `sourceNamespaces` 必须允许它；Argo CD RBAC 还必须以 `<project>/<namespace>/<application>` 形式匹配。单独创建对象不会同时打开这些门。

另外，这会改变 Kubernetes 层对 Application CR 的读写要求：Argo CD 组件和管理员自动化需要在这些 namespace 上拥有必要权限。`sourceNamespaces: ["*"]` 虽然方便，却可能让一个团队直接放置另一个团队的 Application；项目名仍不能代替 namespace 边界。建议以显式列表列出团队 namespace，并测试“项目允许但 namespace 未打开”和“namespace 打开但 RBAC 拒绝”两种情况。

### 多实例：控制面隔离与资源归属是两件事

两个 Argo CD namespace 已经隔离各自的 Application、Project、repository 和组件 Secret；这不等于隔离它们部署到同一个目标集群的资源。多个实例管理同一集群时，应让 `argocd-cm` 的 `installationID` 互异，使资源带上实例标识。推荐资源跟踪使用 `annotation`，若工具生态需要 `app.kubernetes.io/instance`，可选 `annotation+label`；不要仅依靠可冲突的 label 值。

`namespace-install.yaml` 是常见的控制面最小权限安装思路，但各实例仍要为实际目标资源配置 Kubernetes RBAC。HA controller 的多个 replica 是同一实例内部扩展，不是多治理域。变更 tracking method 或 installation ID 后必须重新同步应用并检查 orphan/prune 预览；仅看到两个 UI 都展示同名 Deployment，不能证明所有权已隔离。

### 一次变更应留下四类证据

治理审查不只检查配置键，更要证明每道门的结果。第一类证据是策略输入：保存实际 `argocd-rbac-cm` 的 policy CSV、默认 policy 和测试主体，避免只截图用户组页面。第二类证据是 AppProject 的真实拒绝结果，例如同一用户把 source URL 改成不在白名单的仓库，或把 destination 改成其他 namespace；预期不是同步失败，而是出现明确的项目校验错误。第三类是仓库读取结果：仅测试凭据 Secret 存在并不够，应证明 repo-server 能解析目标仓库，同时使用错误 token 时得到认证失败。第四类是目标 API 审计：记录控制器 ServiceAccount 对某个 group/resource 执行 get、list、patch 或 delete 的结果，不要用集群管理员 kubectl 的成功代替控制器视角。

审查顺序应从窄到宽。先创建一个只允许单一 repository、单一 cluster/namespace、少量资源种类的项目，再逐项增加必需白名单；不要从 `*` 开始删除。Argo RBAC 同理，先给测试主体 `get`，分别测试是否能读取其他项目，再增加具体 Application 的 `sync`。任何允许团队管理 Project、repository Secret 或 `argocd-rbac-cm` 的权限，都相当于允许修改治理规则本身，应与普通 Application 部署权限分开。

Project、凭据与资源追踪共同使用名称时也容易混淆。Application 的 `spec.project` 是治理域选择；repository Secret 的 `project` 只限定凭据连接记录；resource tracking annotation 上的 Application 名与 namespace 是资源归属，不会反向授予团队权限。排查时应把四者逐列记录为“对象、值、读者、授权者”。例如项目名可被用户看到，但用户不能因此读取项目拥有的全部仓库 Secret；installation ID 也不决定 RBAC 主体，它只帮助多个实例识别自己的资源。

### 变更窗口的回滚原则

打开跨 namespace 或修改资源追踪都会改变控制平面的观察范围和资源解释，因此不能只做一次成功同步。变更前先列出受影响 Application、目标 GVK 和预期 orphan 数；变更后先做 dry/compare 和无 prune 的小范围验证，再启用自动同步或 prune。若 tracking method 改变，必须重新同步让资源获得新标识；若安装标识冲突，先停止其中一个实例的自动同步，避免两者持续争抢 annotation。无法回滚到旧 tracking method 时，至少能依据旧资源注释、Application 名和 namespace 建立人工对账表。治理变更的成功标准不是“UI 变绿”，而是旧实例不再认领新实例资源、拒绝路径仍拒绝、目标 API 审计没有异常主体扩大。

## 动手实验

本实验只让 Argo CLI 在本机判定策略，不连接生产集群，因此也不需要 kubeconfig。固定 v3.5.0，先验证 deny 优先于 allow：

```bash
set -eu
LAB="$HOME/argocd-governance-lab"
mkdir -p "$LAB/bin"
cd "$LAB"
curl -fsSLo bin/argocd https://github.com/argoproj/argo-cd/releases/download/v3.5.0/argocd-linux-amd64
chmod +x bin/argocd
cat > policy.csv <<'EOF'
p, role:operator, applications, sync, team/*, allow
p, role:operator, applications, sync, team/blocked, deny
g, alice, role:operator
EOF
bin/argocd admin settings rbac can alice sync applications 'team/blocked' \
  --policy-file policy.csv --use-builtin-policy=false
bin/argocd admin settings rbac can alice sync applications 'team/allowed' \
  --policy-file policy.csv --use-builtin-policy=false
```

**预期输出：** deny 对象先输出 `No`，另一个匹配通配 allow 的对象输出 `Yes`。

再删除 deny 行，验证“同一动作、同一策略文件”只因边界规则变化而变成 allow：

```bash
grep -v 'team/blocked, deny' policy.csv > policy.allow.csv
bin/argocd admin settings rbac can alice sync applications 'team/blocked' \
  --policy-file policy.allow.csv --use-builtin-policy=false
```

**预期输出：** `Yes`。这一步证明的不是目标集群 RBAC，而只是 Argo CD 策略引擎判定；若要完整验证，还应在测试集群用最小 ServiceAccount 分别验证 get、create 和 patch。Kubernetes v1.36 可按同一实验接入；v1.37 的版本支持**需验证**。

清理：

```bash
cd "$HOME"
rm -rf "$LAB"
```

## 常见误区与排障

- **误区：有 `sync` 就能部署任何内容。** 排障：先问三类对象名是否分别合法：`<project>/<app>`、`<project>/<namespace>/<app>`；再核对 AppProject source/destination/resource。
- **误区：repository Secret 是权限。** 它只提供连接信息；真正的项目围栏在 AppProject，用户动作权限在 Argo RBAC。
- **误区：目标 API 403 应回改 Casbin。** 读取控制器或 sync operation 的 `Forbidden`、主体和 verb；403 指向目标 Kubernetes RBAC，Argo `PermissionDenied` 才是另一层。
- **误区：两个 namespace 的实例天然互不干扰。** 控制面对象隔离了，但共享目标资源仍可能冲突；检查 installation ID、tracking annotation 和 prune 预览。
- **误区：apps-in-any-namespace 只需一个命令。** 逐项检查组件允许的 namespace、Project 的 `sourceNamespaces`、三段 RBAC 对象名、Kubernetes 对 Application CR 的权限。

## 自测题

<details markdown="1">
<summary>1. 为什么用户拥有 Argo CD 的 sync 权限仍可能同步失败？</summary>
答案：项目可能拒绝 source、destination 或资源类型；仓库凭据可能缺失；目标集群 ServiceAccount 也可能缺少 API verb。四层需分别验证。
</details>

<details markdown="1">
<summary>2. 全局 <code>repo-creds</code> 模板与 AppProject 有何边界？</summary>
答案：模板按 URL 前缀补齐连接凭据，不能代替项目允许仓库的策略，也不授予用户操作 Application 的权限。
</details>

<details markdown="1">
<summary>3. apps-in-any-namespace 打开时，策略对象为什么变长？</summary>
答案：跨 namespace 对象需要区分同名 Application，v3.5 使用包含 namespace 的项目对象格式；同时仍须全局 namespace 列表与 Project sourceNamespaces 都允许。
</details>

<details markdown="1">
<summary>4. 两个实例同名 Application 发生归属碰撞，先查什么？</summary>
答案：检查各自 installationID 是否不同、tracking method 是否为 annotation/annotation+label，以及资源上的 tracking-id/installation-id；不要只看控制面 namespace。
</details>

## 延伸阅读与参考资料

本文仅使用已打开的 Argo CD v3.5.0 固定标签官方文档与源码：

- [Projects](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/projects.md)
- [RBAC Configuration](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/rbac.md)
- [Applications in any namespace](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/app-any-namespace.md)
- [Declarative Setup](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/declarative-setup.md)
- [Resource Tracking](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/user-guide/resource_tracking.md)
- [Installation](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/installation.md) 与 [tested versions](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/tested-kubernetes-versions.md)
- [repository.go](https://github.com/argoproj/argo-cd/blob/v3.5.0/util/db/repository.go)

## 下一篇预告

下一篇进入 repo-server：同一个 revision 如何由 directory、Helm 或 Kustomize 生成对象；还会解释 Helm `lookup`、Capabilities、Kustomize transformer 顺序，以及渲染之后才开始的三路比较与 apply。