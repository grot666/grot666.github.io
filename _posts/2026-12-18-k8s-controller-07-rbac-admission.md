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

第 6 篇解决的是“这个字段归哪条流程”。字段所有权挡不住一个本来就有权写 spec 的人把副本数改成集群不能接受的值，也挡不住控制器的 ServiceAccount 对自定义资源根本没有动词。这一篇把请求拆成身份、授权和准入三步。实验仍用 kind，集群版本按 1.36、1.37、1.38 理解。ValidatingAdmissionPolicy 的教程要求 1.30 或更高，先看 `kubectl version`。

## 引子

控制器在 kube-system 里能列 Pod，换到业务命名空间就 403。有人把命名空间的 `edit` 绑了上去，内置资源恢复了，自己的 CR 仍然不行。另一边 Git 合并了一份 `replicas: 1` 的 Deployment，RBAC 没报错，对象也写进去了。两件事看起来都像“集群没拦住”，层不一样。授权问的是这个身份能不能对这类资源做这个动词。准入问的是这份对象内容允不允许留下。

## 正文

### 先认证，再授权，最后才准入

访问控制文档把一条已经建立 TLS 的请求分成几步。认证确定它来自哪个用户。授权决定这个用户能不能做这件事。准入控制模块则可以修改或拒绝请求。文档写明：和认证、授权不同，只要有一个准入模块拒绝，请求立刻失败。准入还可以给字段补上默认值。

所以 403 要先看主语。`kubectl auth can-i` 问的是授权，请求还没走到准入。一个身份对 Deployment 的 `create` 可以是 yes，同时被 ValidatingAdmissionPolicy 按副本数拒绝。反过来，Role 里就没有 `create` 的请求，根本到不了 CEL。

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

文档的定义：ServiceAccount 是 Kubernetes 里的一类非人类账号，在集群中提供一个独立身份，对象存在 API Server 里。把身份交给 Pod，是在 Pod spec 里写 `serviceAccountName`。集群再把这个账号的凭证提供给 Pod。

从 v1.22 起，Kubernetes 用 TokenRequest API 取得一个短期、自动轮换的令牌，并把它挂成 projected volume。TokenRequest 产生的是绑定令牌，绑定的是正在使用该 ServiceAccount 的客户端，例如某个 Pod。API Server 还会检查令牌里的对象引用是否还在，并且按对象的 uid 比对。文档举例：删掉挂着 projected ServiceAccount 令牌的 Pod，集群会立刻作废该令牌，TokenReview 立刻失败。

令牌文件的路径在 Pod 配置文档里写成 `/var/run/secrets/kubernetes.io/serviceaccount/token`。同一篇写明：kubelet 会在令牌超过总 TTL 的 80%，或超过 24 小时时，主动请求轮换。这两页没有把“默认总是多少秒”写成一个固定数字。不要从别的笔记背一个小时数进生产。需要确定寿命时，签发时显式给出 `--duration`，再看这份令牌里的实际过期时间。

`kubectl create token` 的文档：

| 参数 | 作用 |
|---|---|
| `--duration` | 请求的寿命。不设或设为 0 时由服务器决定，服务器可以给得更长或更短 |
| `--audience` | 受众。不写则请求一份给 Kubernetes API Server 用的令牌。可重复 |
| `--bound-object-kind` | 绑定对象的种类，文档列出的是 Node、Pod、Secret。设置后必须带名字 |
| `--bound-object-name` | 绑定对象的名字。对象被删除时令牌过期 |
| `--bound-object-uid` | 对象 uid。不写则使用当时已存在对象的 uid |

旧办法是把 ServiceAccount 令牌做成 Secret 再挂进 Pod。文档把它标成不推荐，尤其在规模上来之后，因为那是静态、长期的凭证。v1.24 之前，每个 ServiceAccount 还会自动带一份永久令牌。LegacyServiceAccountTokenNoAutoGeneration 这个 feature gate 在 v1.27 被移除。新集群不要再把 Secret 里的 token 键当成控制器的登录方式。

不想让 Pod 自动拿到凭证，把 Pod spec 的 `automountServiceAccountToken` 设为 `false`。只跑一次性任务、而且任务不访问 API 的 Pod 就该关掉。控制器 Pod 不能关，它没有令牌就无法 reconcile。

### Role 是一份动词名单，Binding 才把名单交给身份

Role 的权限限制在一个命名空间。ClusterRole 不带命名空间，既可以描述集群级资源，也可以描述“所有命名空间里的某类名字空间资源”。RoleBinding 把一份 Role 或 ClusterRole 交给某个命名空间里的主体。ClusterRoleBinding 则在整个集群生效。

动词就是 `get`、`list`、`watch`、`create`、`update`、`patch`、`delete` 这些字符串。控制器只调谐状态时，往往只需要对自己的 CR `get`/`list`/`watch`，外加对 status 子资源的 `update` 或 `patch`。把 `*` 交给业务账号，等于跳过这一篇。

ServiceAccount 作为主体时，用户名的形式是 `system:serviceaccount:` 加命名空间和名字。`kubectl auth can-i` 的文档给了一个可以直接照做的例子：看命名空间 dev 里的 ServiceAccount foo 能不能在 prod 里列 Pod，命令是 `kubectl auth can-i list pods --as=system:serviceaccount:dev:foo -n prod`。同一页写明：你必须有权使用 `--as` 这种 impersonation。kind 上的管理员 kubeconfig 通常可以。`--as` 换成你的只读账号，问的就是它，不是你自己。

默认的 RBAC 会给控制面、节点和控制器留好范围，但不会把 kube-system 之外的 ServiceAccount 授权成能改业务对象。命名空间里自动出现的 `default` 账号也一样。应用应该用自己的 ServiceAccount，而不是把 Role 绑到 `default` 上凑合。

### admin 和 edit 不会自动认识新的 CR

ClusterRole 可以聚合。控制面里有一个控制器监视带 `aggregationRule` 的 ClusterRole，按标签选择其他 ClusterRole，把它们的 rules 并进这一份。面向用户的 `admin`、`edit`、`view` 就是这样扩出来的。文档说：要把规则加进这三个角色，另写一个 ClusterRole，带上下面这些标签里的一个或多个。

```yaml
metadata:
  labels:
    rbac.authorization.k8s.io/aggregate-to-admin: "true"
    rbac.authorization.k8s.io/aggregate-to-edit: "true"
    rbac.authorization.k8s.io/aggregate-to-view: "true"
```

文档自己的例子是给 `stable.example.com` 的 `crontabs` 写两份：一份带 `aggregate-to-admin` 和 `aggregate-to-edit`，动词含写；一份只带 `aggregate-to-view`，动词只有 `get`、`list`、`watch`。没有这份额外的 ClusterRole，`edit` 里就没有 crontabs。新建 CRD 不会因为“我是这个命名空间的管理员”就自动出现在 `admin` 或 `edit` 里。你用 cluster-admin 调试时一切都能写，因为那份 ClusterRole 通常是全动词，不走这条聚合缺口。换成业务命名空间里的 `edit`，缺口就露出来。

内置角色的内容也会随集群版本变。RBAC 文档用 EndpointSlice 举过一次：为了缓解 CVE-2021-25740，用 Kubernetes 1.22 或更高版本创建的集群，聚合的 `edit` 和 `admin` 不再包含对 EndpointSlice 的写权限；更早创建的集群则还留着。所以“我记得 edit 能写这个”要在当前集群上用 `can-i` 再问一次。

### 准入策略：没有 Binding，表达式不生效

ValidatingAdmissionPolicy 自 Kubernetes v1.30 起是 stable。它是校验型准入 webhook 的一种进程内、声明式替代。教程把另一条 MutatingAdmissionPolicy 分开写：那条要求集群 1.36 或更高。本篇实验只做校验，不写变更策略。

概念页写明：至少要有一份 ValidatingAdmissionPolicy，以及一份对应的 ValidatingAdmissionPolicyBinding，策略才会起作用。教程把同一件事说得更直：策略本身什么都不做。实验里先只提交策略、确认副本数为 1 的 Deployment 仍能创建，再提交 Binding，就是在核对这句话。

教程里的表达式是 `object.spec.replicas >= 2`，匹配 `apps/v1` 的 `deployments`，操作是 `CREATE` 和 `UPDATE`。Binding 上的 `validationActions` 教程用的是 `[Deny]`，并用命名空间标签 `kubernetes.io/metadata.name: default` 把范围收在 default。动作的三个值是：

| 动作 | 失败时 |
|---|---|
| Deny | 拒绝请求 |
| Warn | 以警告返回给客户端 |
| Audit | 写进这次 API 请求的审计事件 |

Deny 和 Warn 不能同时用。文档的理由是这会把同一次失败既放进响应体，又放进 HTTP 警告头，纯属重复。`failurePolicy` 的允许值是 `Ignore` 或 `Fail`，默认 `Fail`。表达式本身算出 false，按这些动作执行。表达式编译失败、运行时错误这一类，只有在 `failurePolicy` 为 Fail（或不写，即默认）时才按动作处理。

类型检查写在策略的 status 里。出现 `status.typeChecking` 表示检查做完了；它为空表示没有发现错误。表达式写成 `object.replicas` 而 API 实际在 `object.spec.replicas` 时，警告会出现在 `status.typeChecking.expressionWarnings`。策略“创建成功”不等于表达式指对了字段。

CEL 里教程和概念页会用到的变量包括 `object`。概念页还列出 `oldObject`、`request`、`params`、`namespaceObject`、`authorizer`。本篇实验只用 `object.spec.replicas`，不引入参数对象。

## 动手实验

```bash
kind create cluster --name controller-demo 2>/dev/null || true
kubectl version --client=false
kubectl create namespace rbac-demo --dry-run=client -o yaml | kubectl apply -f -
```

版本低于 1.30 就停在实验 2。ValidatingAdmissionPolicy 按教程不能在更老的集群上做。

### 实验 1：只读账号的负向测试

```bash
kubectl create serviceaccount reader -n rbac-demo
kubectl create role cm-read -n rbac-demo --verb=get,list,watch --resource=configmaps
kubectl create rolebinding reader-cm -n rbac-demo --role=cm-read --serviceaccount=rbac-demo:reader
kubectl auth can-i get configmaps --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
kubectl auth can-i create configmaps --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
```

预期：第一条 can-i 是 `yes`，第二条是 `no`。然后真的发一次 API 请求，而不是只问 can-i：

```bash
kubectl --as=system:serviceaccount:rbac-demo:reader -n rbac-demo get configmaps
kubectl --as=system:serviceaccount:rbac-demo:reader -n rbac-demo create configmap nope --from-literal=k=v
```

预期：get 成功，列表可以是空的。create 被拒绝。错误里是 forbidden，不是准入策略的名字。再签发一份短期令牌，确认命令能跑通，但不要把令牌贴进工单或提交：

```bash
kubectl create token reader -n rbac-demo --duration=10m
```

输出是一长串 JWT。本地把它按 `.` 分成三段，只解码中间那段，能看到 `exp` 和受众。寿命按你请求的 10 分钟去核对。`--duration` 文档允许服务器给不同的寿命，若差得很远，把 payload 里的数字记下来，不要改命令凑一个“应该是一小时”的结论。

对照一下什么都没绑的 default 账号：

```bash
kubectl auth can-i get pods --as=system:serviceaccount:rbac-demo:default -n rbac-demo
```

预期是 `no`。

### 实验 2：edit 不认识文档里的那个 CR

把内置 `edit` 绑给同一个 reader。Role 和 ClusterRole 可以叠在同一个主体上，实验 1 的只读规则还在。

```bash
kubectl create rolebinding reader-edit -n rbac-demo --clusterrole=edit --serviceaccount=rbac-demo:reader
kubectl auth can-i create configmaps --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
kubectl auth can-i create crontabs.stable.example.com --as=system:serviceaccount:rbac-demo:reader -n rbac-demo
kubectl auth can-i create crontabs.stable.example.com
```

预期：作为 reader 创建 ConfigMap 变成 `yes`，创建 `crontabs.stable.example.com` 仍是 `no`。最后一条用的是你自己的管理员身份，kind 上通常是 `yes`。你能写、edit 不能写，就是 cluster-admin 和聚合角色的差别。若最后一条也是 `no`，先确认当前 context 是不是集群管理员，不要改实验 1 的 Role。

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

预期变成 `yes`。若仍是 `no`，等一两秒再问。聚合由控制器把 rules 并进 `edit`，不是标签写上的同一毫秒。这一步不需要真的安装 CronTab 的 CRD。can-i 问的是规则里有没有这个资源和动词。

### 实验 3：策略和绑定是两份对象

先看 default 命名空间有没有教程用的那个标签：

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

预期：创建成功。教程写明策略单独存在时不做任何事。看一眼类型检查，再删掉这次的 Deployment：

```bash
kubectl get validatingadmissionpolicy enforce-multiple-replicas-deployments -o yaml
kubectl delete deployment vap-one
```

`status.typeChecking` 里若出现 expressionWarnings，先改表达式再继续。然后提交绑定，教程用 Deny，范围是 default：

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

预期：`vap-one` 被拒绝，错误里能看到策略名，以及表达式 `object.spec.replicas >= 2`。`vap-two` 成功。若 `vap-one` 也成功，先看 Binding 的 namespaceSelector，再看 `validationActions` 是不是真写成了 Deny。不要把 Deny 和 Warn 写在同一个列表里，教程不允许这种组合。

再用只读账号试一次，确认自己没有把两层混在一起：

```bash
kubectl --as=system:serviceaccount:rbac-demo:reader -n default create deployment vap-as --image=nginx:1.27 --replicas=2
```

预期仍是 forbidden。reader 绑的 `edit` 在 `rbac-demo`，不在 default。这次失败发生在授权，CEL 没有机会说话。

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
| Deny 和 Warn 写在一起，Binding 被拒绝 | 教程写明这两种动作不能同时用 | 负向实验用 `[Deny]`。只想提醒就用 `[Warn, Audit]` |

## 自测题

1. 删掉 Pod 之后，它挂载的 projected ServiceAccount 令牌为什么不能继续用？
2. `kubectl auth can-i` 通过，为什么还不能证明 ValidatingAdmissionPolicy 会放行？
3. 为什么给命名空间绑了 `edit`，新建的 CR 仍然不能创建？
4. 只创建 ValidatingAdmissionPolicy、不创建 Binding 时，`replicas: 1` 的 Deployment 会怎样？
5. `--duration` 不写时，为什么不能假设令牌一定是某个固定秒数？

<details markdown="1"><summary>答案</summary>

1. 文档写明 TokenRequest 的绑定令牌跟客户端对象的寿命走。Pod 被删除后，API Server 按 uid 发现引用不再存在，令牌立即作废，TokenReview 失败。
2. can-i 只做授权。准入在授权之后。Deployment 的 create 可以是 yes，同时表达式 `object.spec.replicas >= 2` 在 Deny 的 Binding 上把 1 个副本拒绝掉。
3. `admin`、`edit`、`view` 通过聚合吸收其他 ClusterRole 的规则。新 CR 不会自动出现在这些规则里。要另写一个带 `rbac.authorization.k8s.io/aggregate-to-edit` 之类标签的 ClusterRole。cluster-admin 能写，不代表 edit 能写。
4. 创建成功。概念页和教程都写明：没有对应的 Binding，策略不起作用。
5. `kubectl create token` 的文档写明：duration 不设或为 0 时由服务器决定，并且服务器可以返回更长或更短的寿命。本篇打开的 ServiceAccount 文档没有给出一个所有集群通用的默认秒数。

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

最后一篇把 reconcile、条件、observedGeneration 和 finalizer 收成一个能在 kind 里跑的最小控制器。它使用的 CRD 会留下来，系列二讲 Lua 健康检查时还要读同一份资源。
