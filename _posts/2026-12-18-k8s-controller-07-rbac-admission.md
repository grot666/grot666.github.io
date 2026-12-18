---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第7篇：身份、RBAC 与准入"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "rbac", "admission"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 7
description: "控制器先要有一个身份。Role 决定它能不能写，ValidatingAdmissionPolicy 决定写进去的对象合不合法。两层都过，请求才落到 etcd。"
---

## 学习目标

- 能说明 ServiceAccount 是集群里的一类非人类账号，令牌不是账号本身。
- 能区分 TokenRequest 签发的绑定令牌和旧的 Secret 长期令牌。
- 能用 Role、RoleBinding 和 `kubectl auth can-i --as` 做一次负向测试。
- 能解释内置的 `admin` / `edit` 不会自动包含你新建的 CR，以及聚合标签补的是哪条规则。
- 能写出一条 ValidatingAdmissionPolicy，并说清没有 Binding 时它不生效。

## 前置知识

第 6 篇讨论的是“这个字段由谁维护”。字段所有权只能避免几套流程同时修改同一字段，挡不住有权限的人把副本数改成不合规的值，也解决不了控制器的 ServiceAccount 对自定义资源没有权限的问题。本文把请求分成身份、授权和准入三道关。实验仍使用 kind，以下内容基于 1.36、1.37、1.38。ValidatingAdmissionPolicy 要求 Kubernetes 1.30 或更高版本，开始前先运行 `kubectl version` 确认。

## 引子

控制器能在 kube-system 中列出 Pod，到了业务命名空间却收到 403。把该命名空间的 `edit` 角色绑给它以后，内置资源可以访问了，自定义资源（CR）还是不行。另一种情况是，Git 合入了一个 `replicas: 1` 的 Deployment，RBAC 没有报错，对象也顺利写进了集群。两件事看似都是“集群没拦住”，其实出在不同环节：授权判断这个身份能否对某类资源执行某个操作，准入则判断对象内容是否可以保留。

## 正文

### 先认证，再授权，最后才准入

一个 TLS 请求进入 API Server 后，通常会先后经过几层检查。认证确认“你是谁”，授权判断“你能不能做这件事”，准入控制则可以修改请求，也可以直接拒绝。与认证和授权不同的是，只要任意一个准入模块拒绝，请求就会失败；准入模块也可以为字段填入默认值。

因此，遇到 403 时要先弄清是哪个身份、在哪一步失败。`kubectl auth can-i` 只检查授权，此时请求还没有进入准入阶段。一个身份可能有 Deployment 的 `create` 权限，最终却因副本数不符合 ValidatingAdmissionPolicy 而被拒绝；反过来，如果 Role 本身没有授予 `create`，请求根本不会走到 CEL 表达式。

```mermaid
flowchart TD
  A[带 TLS 的 API 请求] --> B[认证：你是谁]
  B --> C{授权：这个动词允许吗}
  C -->|否| D[403，准入未执行]
  C -->|是| E{准入：对象内容合法吗}
  E -->|拒绝| F[请求失败，etcd 不变]
  E -->|通过| G[写入]
```

### ServiceAccount 是身份，令牌是它的凭证

ServiceAccount 是 Kubernetes 中供进程或非人类使用的账号，在集群里代表一个独立身份，其对象保存在 API Server 中。要让 Pod 使用某个身份，需要在 Pod spec 中设置 `serviceAccountName`；随后集群会把对应凭证提供给 Pod。

从 v1.22 开始，Kubernetes 会通过 TokenRequest API 申请短期、可自动轮换的令牌，并以 projected volume 挂载给 Pod。TokenRequest 返回的是与使用方绑定的令牌，例如某个 Pod。API Server 会核对令牌中的对象引用和 UID；挂载了该令牌的 Pod 被删除后，令牌会立即失效，TokenReview 随之失败。

Pod 中的令牌文件位于 `/var/run/secrets/kubernetes.io/serviceaccount/token`。kubelet 会在令牌超过总 TTL 的 80%，或超过 24 小时时主动轮换。不过，相关文档并没有规定一个所有集群都适用的“默认总时长”，不要凭其他资料记下某个固定小时数就直接用于生产。需要明确寿命时，应在签发时指定 `--duration`，并检查实际令牌的过期时间。

`kubectl create token` 的文档：

| 参数 | 作用 |
|---|---|
| `--duration` | 请求的寿命。不设或设为 0 时由服务器决定，服务器可以给得更长或更短 |
| `--audience` | 受众。不写则请求一份给 Kubernetes API Server 用的令牌。可重复 |
| `--bound-object-kind` | 绑定对象的种类，文档列出的是 Node、Pod、Secret。设置后必须带名字 |
| `--bound-object-name` | 绑定对象的名字。对象被删除时令牌过期 |
| `--bound-object-uid` | 对象 uid。不写则使用当时已存在对象的 uid |

过去，ServiceAccount 令牌会保存为 Secret，再挂载给 Pod。这种令牌是静态、长期凭证，文档不建议继续使用，集群规模越大，风险和管理成本越明显。在 v1.24 之前，每个 ServiceAccount 还会自动获得一份永久令牌；用于关闭自动生成的 LegacyServiceAccountTokenNoAutoGeneration feature gate 也已在 v1.27 移除。新集群不要再依赖 Secret 中的 `token` 字段来运行控制器。

如果 Pod 不需要访问 API，可以在 Pod spec 中把 `automountServiceAccountToken` 设为 `false`。这适合只完成本地任务的 Pod；控制器 Pod 则不能这样设置，否则没有凭证就无法执行 reconcile。

### Role 是一份动词名单，Binding 才把名单交给身份

Role 只在指定命名空间内生效。ClusterRole 不属于任何命名空间，既可描述集群级资源，也可描述所有命名空间中的某类命名空间资源。RoleBinding 把 Role 或 ClusterRole 授予某个命名空间中的主体，ClusterRoleBinding 则把 ClusterRole 的权限扩展到整个集群。

RBAC 规则中的动词就是 `get`、`list`、`watch`、`create`、`update`、`patch`、`delete` 这些操作。若控制器只负责调谐自己的状态，通常只需对目标 CR 授予 `get`/`list`/`watch`，再为 status 子资源授予 `update` 或 `patch`。给业务账号配置 `*`，等于直接放弃最小权限。

ServiceAccount 作为主体时，其用户名格式是 `system:serviceaccount:<命名空间>:<名称>`。例如，要检查 dev 命名空间中的 ServiceAccount foo 能否在 prod 中列出 Pod，可以运行 `kubectl auth can-i list pods --as=system:serviceaccount:dev:foo -n prod`。使用 `--as` 模拟其他身份需要有 impersonation 权限，kind 的管理员 kubeconfig 通常具备该权限。把 `--as` 换成只读账号后，检查的就是那个账号，而不是当前管理员。

Kubernetes 的默认 RBAC 会为控制面、节点和系统控制器配置必要权限，但不会自动授权 kube-system 之外的 ServiceAccount 修改业务对象。命名空间中自动创建的 `default` ServiceAccount 也遵循这一点。应用应使用独立的 ServiceAccount，而不是图省事把 Role 绑定给 `default`。

### admin 和 edit 不会自动认识新的 CR

ClusterRole 支持聚合：控制面中的控制器会持续监视带有 `aggregationRule` 的 ClusterRole，按照标签挑选其他 ClusterRole，再把它们的 rules 合并进来。常用的 `admin`、`edit`、`view` 就通过这种方式扩展。如果要让新资源进入这些角色，应单独创建一个 ClusterRole，并添加下列一个或多个标签。

```yaml
metadata:
  labels:
    rbac.authorization.k8s.io/aggregate-to-admin: "true"
    rbac.authorization.k8s.io/aggregate-to-edit: "true"
    rbac.authorization.k8s.io/aggregate-to-view: "true"
```

文档示例为 `stable.example.com` 的 `crontabs` 定义了两个角色：第一个带 `aggregate-to-admin` 和 `aggregate-to-edit` 标签，包含写操作；第二个只带 `aggregate-to-view`，仅包含 `get`、`list`、`watch`。如果没有额外创建这样的 ClusterRole，`edit` 中就不会出现 crontabs。仅仅因为某人是命名空间管理员，新建的 CRD 也不会自动加入 `admin` 或 `edit`。使用 cluster-admin 调试时通常仍能操作，因为该角色拥有广泛权限；切换到业务命名空间里的 `edit` 后，聚合规则缺失才会显现。

内置角色的内容也可能随集群版本变化。RBAC 文档以 EndpointSlice 为例：为缓解 CVE-2021-25740，使用 Kubernetes 1.22 或更高版本创建的集群不会再让聚合后的 `edit` 和 `admin` 写 EndpointSlice，而较早创建的集群仍可能保留这项权限。因此，不要只凭记忆判断；应在当前集群上用 `can-i` 验证。

### 准入策略：没有 Binding，表达式不生效

ValidatingAdmissionPolicy 从 Kubernetes v1.30 起成为 stable 功能，可以用进程内的声明式方式完成过去常由校验型准入 webhook 处理的工作。MutatingAdmissionPolicy 是另一项功能，要求集群版本达到 1.36；本文只做校验，不涉及变更策略。

ValidatingAdmissionPolicy 必须与对应的 ValidatingAdmissionPolicyBinding 配合才会生效；只创建 Policy 本身不会产生任何拦截效果。下面先提交 Policy，确认 `replicas: 1` 的 Deployment 仍能创建，再提交 Binding 观察拒绝结果。

本例使用的表达式是 `object.spec.replicas >= 2`，匹配 `apps/v1` 的 `deployments`，检查 `CREATE` 和 `UPDATE` 操作。Binding 将 `validationActions` 设为 `[Deny]`，并通过命名空间标签 `kubernetes.io/metadata.name: default` 把范围限定为 default。可用的动作有三种：

| 动作 | 失败时 |
|---|---|
| Deny | 拒绝请求 |
| Warn | 以警告返回给客户端 |
| Audit | 写进这次 API 请求的审计事件 |

Deny 和 Warn 不能同时使用，因为这会让同一次失败既出现在响应体中，又通过 HTTP 警告头返回。`failurePolicy` 只接受 `Ignore` 或 `Fail`，默认值是 `Fail`。当表达式返回 false 时，会执行配置的动作；表达式编译失败或运行时出错时，也只有 `failurePolicy` 为 `Fail`（包括省略该字段时）才会按这些动作处理。

类型检查结果写在策略的 status 中。`status.typeChecking` 出现说明检查已经完成；其中为空表示没有发现问题。比如，误写成 `object.replicas` 而实际字段是 `object.spec.replicas` 时，警告会出现在 `status.typeChecking.expressionWarnings`。能够创建策略，不代表其中的表达式一定引用了正确字段。

CEL 可以使用 `object` 等变量；Kubernetes 文档还列出了 `oldObject`、`request`、`params`、`namespaceObject`、`authorizer`。本文的实验只读取 `object.spec.replicas`，不引入参数对象。

## 动手实验

```bash
kind create cluster --name controller-demo 2>/dev/null || true
kubectl version --client=false
kubectl create namespace rbac-demo --dry-run=client -o yaml | kubectl apply -f -
```

如果集群版本低于 1.30，请只做前两个实验。ValidatingAdmissionPolicy 无法在更早的版本上按本文方式运行。

### 实验 1：只读账号的负向测试

```bash
kubectl create serviceaccount reader -n rbac-demo
kubectl create role cm-read -n rbac-demo --verb=get,list,watch --resource=configmaps
kubectl create rolebinding reader-cm -n rbac-demo --role=cm-read --serviceaccount=rbac-demo:reader
kubectl auth can-i get configmaps --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
kubectl auth can-i create configmaps --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
```

预期结果是，第一条 can-i 返回 `yes`，第二条返回 `no`。接下来实际发起 API 请求，验证结果与权限检查一致：

```bash
kubectl --as=system:serviceaccount:rbac-demo:reader -n rbac-demo get configmaps
kubectl --as=system:serviceaccount:rbac-demo:reader -n rbac-demo create configmap nope --from-literal=k=v
```

预期 `get` 会成功，列表为空也正常；`create` 会被拒绝，并返回 forbidden，而不是某条准入策略的名称。再签发一个短期令牌，确认命令可用，但不要把令牌复制到工单或提交到仓库：

```bash
kubectl create token reader -n rbac-demo --duration=10m
```

命令会输出一长串 JWT。可在本地按 `.` 分成三段，只解码中间的 payload，就能看到 `exp` 和受众。对照请求的 10 分钟核实寿命；由于 `--duration` 只是请求值，服务器可以返回不同的时长。如果实际结果相差较大，应以 payload 中的数字为准，不要改参数去凑出某个想当然的“固定时长”。

对照一下什么都没绑的 default 账号：

```bash
kubectl auth can-i get pods --as=system:serviceaccount:rbac-demo:default -n rbac-demo
```

预期是 `no`。

### 实验 2：edit 不认识文档里的那个 CR

把内置的 `edit` 角色也绑定给 reader。多个 Role 和 ClusterRole 的权限会叠加到同一个主体上，因此实验 1 中的只读规则仍然有效。

```bash
kubectl create rolebinding reader-edit -n rbac-demo --clusterrole=edit --serviceaccount=rbac-demo:reader
kubectl auth can-i create configmaps --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
kubectl auth can-i create crontabs.stable.example.com --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
kubectl auth can-i create crontabs.stable.example.com
```

预期 reader 创建 ConfigMap 的结果会变为 `yes`，创建 `crontabs.stable.example.com` 仍为 `no`。最后一条命令使用当前管理员身份，在 kind 中通常返回 `yes`。管理员能操作、`edit` 不能操作，正是 cluster-admin 与聚合角色的差别。如果最后一条也返回 `no`，先检查当前 context 是否具有集群管理员权限，不要去修改实验 1 的 Role。

把文档中的聚合规则提交上去：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: aggregate-cron-tabs-edit
  labels:
    rbac.authorization.k8s.io/aggregate-to-admin: "true"
    rbac.authorization.k8s.io/aggregate-to-edit: "true"
rules:
- apiGroups: ["stable.example.com"]
  resources: ["crontabs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

```bash
kubectl apply -f aggregate-cron-tabs-edit.yaml
kubectl auth can-i create crontabs.stable.example.com --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
```

预期结果会变为 `yes`。如果仍为 `no`，等一两秒再检查；聚合控制器需要一点时间把 rules 合并到 `edit`。此处不必真正安装 CronTab CRD，因为 can-i 只检查 RBAC 规则是否包含对应资源和动词。

### 实验 3：策略和绑定是两份对象

先检查 default 命名空间是否带有本例所需的标签：

```bash
kubectl get ns default --show-labels
```

标签里应有 `kubernetes.io/metadata.name=default`。没有的话，后面的 Binding 不会命中，拒绝也不会发生。

只提交策略，不提交 Binding。存成 `vap.yaml` 的前半：

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: enforce-multiple-replicas-deployments
spec:
  matchConstraints:
    resourceRules:
    - apiGroups: ["apps"]
      apiVersions: ["v1"]
      resources: ["deployments"]
      operations: ["CREATE", "UPDATE"]
  validations:
  - expression: "object.spec.replicas >= 2"
```

```bash
kubectl apply -f vap.yaml
kubectl create deployment vap-one --image=nginx:1.27 --replicas=1
```

预期 Deployment 可以成功创建，因为单独存在的 Policy 不会生效。检查类型检查结果后删除这次创建的 Deployment：

```bash
kubectl get validatingadmissionpolicy enforce-multiple-replicas-deployments -o yaml
kubectl delete deployment vap-one
```

如果 `status.typeChecking` 中出现 expressionWarnings，应先修正表达式。然后提交 Binding；本例使用 Deny，并将范围限定为 default：

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: enforce-multiple-replicas-deployments-binding
spec:
  policyName: enforce-multiple-replicas-deployments
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: default
```

```bash
kubectl apply -f vap-binding.yaml
kubectl create deployment vap-one --image=nginx:1.27 --replicas=1
kubectl create deployment vap-two --image=nginx:1.27 --replicas=2
```

预期 `vap-one` 会被拒绝，错误中会包含策略名和表达式 `object.spec.replicas >= 2`；`vap-two` 则创建成功。如果 `vap-one` 也通过了，先检查 Binding 的 namespaceSelector，再确认 `validationActions` 是否为 Deny。不要在同一个列表中同时配置 Deny 和 Warn，这种组合不被支持。

再用只读账号试一次，确认自己没有把两层混在一起：

```bash
kubectl --as=system:serviceaccount:rbac-demo:reader -n default create deployment vap-as --image=nginx:1.27 --replicas=2
```

预期仍会得到 forbidden。reader 的 `edit` 绑定只在 `rbac-demo` 中生效，不适用于 default，所以请求在授权阶段就被拒绝，CEL 表达式根本没有执行。

### 清理

```bash
kubectl delete deployment vap-two --ignore-not-found
kubectl delete validatingadmissionpolicybinding enforce-multiple-replicas-deployments-binding --ignore-not-found
kubectl delete validatingadmissionpolicy enforce-multiple-replicas-deployments --ignore-not-found
kubectl delete clusterrole aggregate-cron-tabs-edit --ignore-not-found
kubectl delete namespace rbac-demo --ignore-not-found
```

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| can-i 是 yes，创建仍失败，错误里有策略名 | 授权已过，准入拒绝了内容 | 看 Binding 的 validationActions 和表达式，不要去加 Role |
| 错误是 forbidden，没有策略名 | Role 或 Binding 没给这个命名空间的这个动词 | 用同一条 `--as` 做 can-i。不要先改 CEL |
| 只提交了 ValidatingAdmissionPolicy，什么都没拦住 | 没有 Binding 时策略不生效 | 补 ValidatingAdmissionPolicyBinding |
| 命名空间的 edit 能写 ConfigMap，不能写自己的 CR | 聚合角色不含这份 CR，直到你提交带标签的 ClusterRole | 不要改成 cluster-admin 凑合。补 aggregate-to-edit |
| 把 Secret 里的 token 挂进控制器 | v1.24 之前的长期令牌，文档已不推荐 | 用 TokenRequest。Pod 里走 projected volume，集群外用 `kubectl create token` 并写上 duration |
| Deny 和 Warn 写在一起，Binding 被拒绝 | 这两个动作不允许同时配置 | 拒绝实验使用 `[Deny]`；只想提醒时使用 `[Warn, Audit]` |

## 自测题

1. 删掉 Pod 之后，它挂载的 projected ServiceAccount 令牌为什么不能继续用？
2. `kubectl auth can-i` 通过，为什么还不能证明 ValidatingAdmissionPolicy 会放行？
3. 为什么给命名空间绑了 `edit`，新建的 CR 仍然不能创建？
4. 只创建 ValidatingAdmissionPolicy、不创建 Binding 时，`replicas: 1` 的 Deployment 会怎样？
5. `--duration` 不写时，为什么不能假设令牌一定是某个固定秒数？

<details markdown="1"><summary>答案</summary>

1. TokenRequest 签发的绑定令牌与客户端对象的生命周期相关。Pod 被删除后，API Server 按 UID 发现引用的对象已不存在，令牌立即失效，TokenReview 随之失败。
2. can-i 只检查授权，而准入发生在授权之后。Deployment 的 create 可以返回 yes，但副本数为 1 时，`object.spec.replicas >= 2` 仍可通过配置为 Deny 的 Binding 拒绝请求。
3. `admin`、`edit`、`view` 会通过聚合吸收其他 ClusterRole 的规则，但新 CR 不会自动加入。需要另建一个带有 `rbac.authorization.k8s.io/aggregate-to-edit` 等标签的 ClusterRole。cluster-admin 能写，不表示 edit 也能写。
4. Deployment 会创建成功。没有对应的 Binding，Policy 不会生效。
5. duration 不设置或设为 0 时，实际寿命由服务器决定，服务器也可以返回比请求值更长或更短的结果。ServiceAccount 文档没有规定一个适用于所有集群的默认秒数。

</details>

## 延伸阅读与参考资料

- [Controlling Access to the Kubernetes API](https://kubernetes.io/docs/concepts/security/controlling-access/)：认证之后才授权，准入模块可以修改或拒绝请求。
- [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)：TokenRequest、绑定令牌、删除 Pod 后令牌作废，以及不推荐的 Secret 令牌。
- [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)：令牌路径，以及 kubelet 在 TTL 的 80% 或 24 小时后轮换。
- [kubectl create token](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_token/)：`--duration`、`--audience` 和 `--bound-object-*`。
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)：Role 与聚合标签，`aggregate-to-admin` / `aggregate-to-edit` / `aggregate-to-view`。
- [kubectl auth can-i](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/)：用 `--as=system:serviceaccount:命名空间:名字` 做检查。
- [Validating Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)：v1.30 起 stable，`failurePolicy` 默认 Fail，必须搭配 Binding。
- [Explore Validating and Mutating Admission Policies](https://kubernetes.io/docs/tutorials/cluster-management/admission-policies/)：`object.spec.replicas >= 2`、`validationActions`，以及 MutatingAdmissionPolicy 需要 1.36 或更高。

## 下一篇预告

最后一篇会把 reconcile、conditions、observedGeneration 和 finalizer 组合成一个能在 kind 中运行的最小控制器。其中创建的 CRD 会保留，系列二讲解 Lua 健康检查时还会继续使用。
