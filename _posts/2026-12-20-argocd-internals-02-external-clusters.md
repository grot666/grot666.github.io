---
layout: post
title: "Argo CD 内部原理 · 第2篇：外部集群连接、凭证与 TLS"
date: 2026-12-20
author: yucheng YAN
tags: ["Argo CD", "external cluster", "Kubernetes", "TLS", "ServiceAccount"]
series: "argocd-internals"
series_title: "Argo CD 从会用到懂原理"
series_order: 2
description: "拆解 Argo CD cluster Secret、目标 API TLS、ServiceAccount bearer token、RBAC 与凭证轮换。"
---

## 学习目标

- 读懂 `argocd.argoproj.io/secret-type: cluster` Secret 的 `server` 与 JSON `config`。
- 区分网络可达、TLS 服务端验证、API 身份认证和 RBAC 授权，给出每层的可测证据。
- 解释 CA、server、TLS `serverName`/SNI、client certificate 与 bearer token 的不同职责。
- 在 Argo CD v3.5.0 控制集群连接 Kubernetes 1.37 目标集群，并完成一次 Deployment。
- 轮换 ServiceAccount token，证明旧指纹失效、新凭据可继续读取和写入目标 API。

## 前置知识

你应理解 kubeconfig 的 cluster/user/context、Kubernetes ServiceAccount、bearer token、证书 SAN 与 RBAC。实验使用管理集群 Kubernetes 1.36.4、目标集群 1.37.0；Argo CD 固定 v3.5.0。不同环境的证书扩展和 kind 版本可能不同，**需验证**：

```bash
kind version
kubectl version --client
argocd version --client
openssl version
```

## 引子

“添加集群”并不是把 kubeconfig 文件复制给 Argo CD。它是在管理集群创建一条 cluster Secret，必要时在目标集群创建专用 ServiceAccount、Binding 和 token；之后 application-controller 从 Secret 重建 Kubernetes REST client。任何一个阶段失败，都可能只留下 `Unknown` 或 `ComparisonError`，所以必须把地址、证书、身份和权限逐层拆开。

## 正文

### cluster Secret 是一条连接描述

v3.5 声明式安装文档规定：标记 `argocd.argoproj.io/secret-type: cluster` 的 Secret 以 `server` 表示目标 API，并在 `config` 中保存凭据和 TLS/transport 配置。Argo CD 固定源码 [`util/db/cluster.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/db/cluster.go) 负责把这类 Secret 读为 `Cluster`；[`pkg/apis/application/v1alpha1/types.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/pkg/apis/application/v1alpha1/types.go) 定义 `ClusterConfig` 与 `TLSClientConfig`。[官方声明式配置](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/#clusters)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: target-cluster-example
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: cluster
stringData:
  name: target-lab
  server: https://api.example.invalid:6443
  config: |
    {
      "bearerToken": "<redacted>",
      "tlsClientConfig": {
        "caData": "<base64-CA-bundle>",
        "serverName": "api.example.invalid"
      }
    }
```

普通 kubeconfig 有 `clusters`、`users`、`contexts` 三组；这里已把目标绑定为单一连接：`server` 来自 cluster，`config` 包含 user 的 token/certificate 和 transport 选项，`name` 是 Argo CD 侧标识。controller 不会再依赖运行 `argocd` 那台机器上的 `current-context` 或 `$KUBECONFIG`。

这项映射可以用于安全审计：先核对 Secret 的 `server` 是否就是 Application `destination.server`，再确认 config 中的 CA 属于该 API、认证材料属于预期 ServiceAccount，最后在目标集群检查 Binding。一个名称看似正确的 Secret 不能作为连接同一性；服务器地址、证书指纹和 token 所属主体才是可验证属性。`name`、Secret metadata name、kubeconfig context 和 Application destination name 是不同维度，迁移或重命名时不要只改其中一个。重复 server 是否合并、label 是否用于 ApplicationSet selector，也应由控制面约定决定，而不能从 UI 显示名称推断。

内置集群连接 `https://kubernetes.default.svc` 是一个特殊情况：控制器位于该集群时，可以使用集群内服务和自身 ServiceAccount 环境。外部集群没有这项便利条件，必须显式保存 endpoint、CA 和认证材料。把 in-cluster kubeconfig 复制到外部地址，或把外部 `127.0.0.1` 原样写入 Secret，都会混淆两个网络位置。即使 CA 与 token 正确，连接仍可能因为 controller Pod 无法路由目标地址而失败。

### 四层检查：连接、证书、认证、授权

```mermaid
flowchart LR
  C[application-controller] --> N[server: DNS / IP / port]
  N --> T[TLS: CA + SAN / serverName]
  T --> A[bearer token 或 client cert]
  A --> R[Kubernetes RBAC / authorization]
  R --> K[目标 API]
  S[(cluster Secret)] -.server + config.-> C
```

1. **可达**是 socket、路由、DNS 和 proxy 问题。笔记本能访问 `127.0.0.1`，不代表 controller Pod 能访问；kind 的宿主机 127.0.0.1 往往必须换为 Pod 可达的控制面 IP。
2. **TLS 验证**确认服务端身份：客户端用 `caData` 验证服务端证书链，并把 URL 主机或显式 `serverName` 与证书标识匹配。`serverName` 也参与 SNI；源码注释明确，若为空则使用连接主机。它不是 Kubernetes username。
3. **API 认证**识别客户端。ServiceAccount bearer token 或客户端证书让 apiserver 生成身份；Kubernetes 官方说明认证与后续授权是独立阶段，凭证有效不代表有动作权限。[Kubernetes 认证](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
4. **RBAC 授权**判断该主体是否可 list/watch/get/create/patch/delete。Argo CD 能读 Secret，并不自动授予目标集群权限。[Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

`insecure: true` 只跳过服务端证书验证，既不修复 DNS，也不认证令牌，且会扩大中间人风险。401 通常是无有效身份；403 表明身份被识别后某请求被拒绝，但仍应读原始动作与资源。`x509: certificate signed by unknown authority` 应看 CA，而不是给 ClusterRole 加权限。

一次故障只在其最早失败的层排查。例如 TCP 连接超时不必先轮换 token；证书链错误不应先重建 ServiceAccount；401 不是把 `get` 改为 `*` 的理由。先从 controller 网络做 DNS/TCP 验证，再用与 `server`/SNI 相同的参数做 TLS 检查，最后用短期测试凭据调用 `/version` 或 discovery，确认身份和授权。工具返回的成功只覆盖那次动作：能够 discovery 不代表能 watch 某 CRD，能 list Deployment 不代表能创建 Namespace 或删除 cluster-scoped 资源。

Kubernetes 版本还影响 API discovery 与资源 schema。本文选择 1.36/1.37 是兼容性基准，不表示所有 Argo CD v3.5.x 只支持这两个 minor；版本支持矩阵与发行说明才是权威。发布前的**需验证**项是运行两端 `kubectl version`、记录 node image、检查 Argo controller 镜像 digest，并用固定 Application 观察 discovery 是否成功。不要把旧实验的 API 版本或 kind 证书布局直接套入新 Kubernetes。

四层验证也可以做成表格化证据。网络层保存解析结果、目标端口和来自 application-controller Pod 的连接测试；TLS 层保存 CA 来源、服务端证书 SAN 和校验结果；认证层保存 username/groups 以及目标 token Secret 的变更时间；授权层保存具体 verb/resource/namespace 的 `auth can-i`。只保存“连接成功/失败”会丢失造成同名错误的前因。应用发布时还要区分比较请求的只读权限与同步写权限：controller 能看见对象并不代表能 PATCH，某个命名空间能创建 Deployment 也不代表能管理 ClusterRole。

验证命令最好从与 controller 相同的网络边界执行，而不是仅在开发机运行。开发机旁路代理或拥有不同 DNS，结论不能证明 Pod 内同样可达；若结果不一致，应把两套 DNS、路由和代理配置并列记录。证书则要保留校验时使用的 CA 与主机名，否则“openssl 成功”也可能只是使用系统信任链完成了另一条链的验证。

### ServiceAccount 与 `argocd cluster add`

`argocd cluster add` 读取指定 kubeconfig context，并在目标集群默认创建 `kube-system/argocd-manager`、对应 ClusterRole/Binding；v3.5.0 源码随后读取名为 `argocd-manager-long-lived-token` 的 ServiceAccount token Secret，把 token 写进管理集群的 cluster Secret。[固定源码 `cluster.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/cmd/argocd/commands/cluster.go) 和 [固定源码 `clusterauth.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/clusterauth/clusterauth.go)

这是一种 Kubernetes 1.24 以后仍需显式创建的长寿 token Secret，不是 Pod 挂载的短期投射 token。它适合由 Argo CD 外部持有，但轮换必须同时考虑目标集群 token Secret 和管理集群 cluster Secret。删除目标 token Secret 会使旧 token 失去后备凭据对象；重新 `cluster add --upsert` 才能生成并保存新 token。只删除控制面的 cluster Secret，目标 RBAC/token 并不会自动消失。

长寿 token 轮换还需要恢复与回滚计划。先记录 cluster Secret 的 server、name、labels/annotations 与脱敏 config key，随后创建替代 token；更新控制面并观察至少一次 reconciliation 成功后，再撤销旧 token。若必须使用 `cluster add` 重建，也要保留原集群标签，否则 ApplicationSet 的 cluster generator 可能改变生成集合。轮换仅改变认证材料，不应顺带修改 ClusterRole。实验通过两次 Secret token 的 SHA-256 指纹证明值不同，同时通过 Argo status 证明 controller 已使用新连接；指纹不是 bearer token 本身，可安全用于对照但不能替代审计。

### transport 与 API 认证不要合并

`config` 的 transport 字段可能含 `proxyUrl`、压缩、`insecure`、`serverName`、CA、客户端证书；`bearerToken` 则放在 HTTP Authorization 后进入 Kubernetes 认证。客户端证书同时依赖 TLS transport 和 apiserver 对客户端证书的认证配置，它仍不是“CA”。CA 数据验证服务端证书；客户端 `certData/keyData` 才声明客户端身份；二者方向不同。

SNI 是 TLS 握手的服务名称，用于同一入口选择证书；证书 hostname 验证决定你连接的是否是预期服务。Kubernetes 授权器不知道 SNI，只有认证后的 username/groups 和请求属性。因此“浏览器能通过服务器名访问”不保证 controller 的 URL/SNI/CA 组合正确。

配置时优先让 `server` 使用证书已有 SAN 的稳定 DNS 名，并由受信 CA 签发。只有 endpoint 因代理、IP 或网关必须与证书名称不同，而实际握手名称明确且受控时，才使用 `serverName`；它不能让错误 CA 变得可信，也不能绕过 API 的令牌验证。排查代理时还要确认代理只负责 TCP/TLS 路由，还是终止 TLS。后者需要验证 controller 信任的是代理证书、目标证书是否被二次封装，且 SNI 是否转发；这不能靠把 `insecure` 设为 true 一次性掩盖。

cluster Secret 位于控制面命名空间，读取它的主体也能得到 bearer token；Secret 的 base64 编码不是加密。实验只输出 token 是否存在和长度，生产还应限制 Secret 的 list/get 权限、开启审计并考虑 etcd 静态加密。轮换窗口内应先生成新凭据并更新 Secret，之后确认 controller 成功，再作废旧凭据；若先删除旧 token 又因更新失败，就会让所有连接立即变成认证错误。多集群环境还要保存 server 指纹与 Secret 名称映射，避免把另一个集群的新 token 写入同名记录。

## 动手实验

实验构造两个 kind 集群：1.36.4 管理平面、1.37.0 目标集群。全部临时文件保存在实验目录，不打印 token。

```bash
set -euo pipefail
LAB="$HOME/argocd-clusters-lab"
mkdir -p "$LAB/bin"
cd "$LAB"
curl -fsSLo bin/kubectl https://dl.k8s.io/release/v1.36.4/bin/linux/amd64/kubectl
curl -fsSLo bin/kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
curl -fsSLo bin/argocd https://github.com/argoproj/argo-cd/releases/download/v3.5.0/argocd-linux-amd64
chmod +x bin/*
export PATH="$LAB/bin:$PATH"
kind create cluster --name argocd-mgmt --image kindest/node:v1.36.4
kind create cluster --name argocd-target --image kindest/node:v1.37.0
kubectl config use-context kind-argocd-mgmt
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server deployment/argocd-repo-server --timeout=300s
```

kind 宿主机 kubeconfig 使用 `127.0.0.1`；改成两个 kind 节点共享 Docker `kind` 网络中的控制面 IP：

```bash
TARGET_IP="$(docker inspect argocd-target-control-plane |
  python3 -c 'import json,sys; print(json.load(sys.stdin)[0]["NetworkSettings"]["Networks"]["kind"]["IPAddress"])')"
kind export kubeconfig --name argocd-target --kubeconfig target.kubeconfig
kubectl --kubeconfig target.kubeconfig config set-cluster kind-argocd-target \
  --server="https://${TARGET_IP}:6443"
kubectl --kubeconfig target.kubeconfig cluster-info
openssl s_client -connect "${TARGET_IP}:6443" -servername "$TARGET_IP" </dev/null 2>/dev/null |
  openssl x509 -noout -subject -issuer -ext subjectAltName
```

登录 Argo CD 并添加目标。下面的输出文件只保存端口转发日志和配置，不包含 token：

```bash
kubectl -n argocd port-forward svc/argocd-server 8443:443 >port-forward.log 2>&1 &
echo $! > port-forward.pid
PASS="$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d)"
argocd login localhost:8443 --username admin --password "$PASS" --insecure
argocd cluster add kind-argocd-target --kubeconfig target.kubeconfig \
  --cluster-endpoint kubeconfig --name target-lab -y --insecure
argocd cluster list --insecure
CLUSTER_SECRET="$(kubectl -n argocd get secret \
  -l argocd.argoproj.io/secret-type=cluster -o jsonpath='{.items[0].metadata.name}')"
kubectl -n argocd get secret "$CLUSTER_SECRET" -o jsonpath='{.data.config}' |
  base64 -d | python3 -c 'import json,sys; c=json.load(sys.stdin); t=c.get("tlsClientConfig",{}); print(json.dumps({"tokenPresent":bool(c.get("bearerToken")),"configKeys":sorted(c),"tlsKeys":sorted(t),"caDataLength":len(t.get("caData",""))}))'
```

**预期输出要点**：目标 API 可访问且证书 SAN 包含目标 IP；cluster list 中 `target-lab` 为 Successful；脱敏 JSON 含 `tokenPresent: true`、`caDataLength` 大于零，不含 token。若 TLS 失败，先比较 URL 主机、SAN 与管理集群内部解析，不要改 RBAC。

部署固定仓库提交到目标，再轮换凭据：

```bash
TARGET_SERVER="$(kubectl -n argocd get secret "$CLUSTER_SECRET" -o jsonpath='{.data.server}' | base64 -d)"
cat > target-app.yaml <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: external-guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: 8088f4c0d970abb09e250248cc97e35623447cb5
    path: guestbook
  destination:
    server: $TARGET_SERVER
    namespace: guestbook-target
  syncPolicy:
    automated: {}
    syncOptions: [CreateNamespace=true]
EOF
kubectl apply -f target-app.yaml
kubectl -n argocd wait --for=jsonpath='{.status.sync.status}'=Synced application/external-guestbook --timeout=300s
kubectl --kubeconfig target.kubeconfig -n guestbook-target get deploy,svc
OLD_TOKEN_SHA="$(kubectl --kubeconfig target.kubeconfig -n kube-system get secret \
  argocd-manager-long-lived-token -o jsonpath='{.data.token}' | sha256sum | cut -d' ' -f1)"
kubectl --kubeconfig target.kubeconfig -n kube-system delete secret argocd-manager-long-lived-token
argocd cluster add kind-argocd-target --kubeconfig target.kubeconfig \
  --cluster-endpoint kubeconfig --name target-lab --upsert -y --insecure
NEW_TOKEN_SHA="$(kubectl --kubeconfig target.kubeconfig -n kube-system get secret \
  argocd-manager-long-lived-token -o jsonpath='{.data.token}' | sha256sum | cut -d' ' -f1)"
test "$OLD_TOKEN_SHA" != "$NEW_TOKEN_SHA"
argocd cluster list --insecure
kubectl -n argocd get app external-guestbook -o jsonpath='{.status.sync.status}{"\n"}{.status.health.status}{"\n"}'
```

**预期输出要点**：目标集群有 guestbook 的 Deployment/Service；两次 token SHA 指纹不同；轮换后 cluster list 仍为 Successful，Application 保持 `Synced`/`Healthy`。不要把 SHA 之外的 token 放进日志或工单。

**清理**：

```bash
kill "$(cat port-forward.pid)"
kind delete cluster --name argocd-target
kind delete cluster --name argocd-mgmt
cd "$HOME"
rm -rf "$LAB"
```

## 常见误区与排障

| 现象 | 更可能的阶段 | 需验证与命令 |
|---|---|---|
| connection refused / timeout | 网络或 server 地址 | 从 controller Pod 验证 DNS/端口；检查 `clusterSecret.data.server` |
| unknown authority | CA 或证书链 | `openssl s_client ... | openssl x509 -ext subjectAltName`；核对 `config.tlsClientConfig.caData` |
| hostname/IP not in SAN | TLS 名称 | 对照 URL host 与 SAN；仅当确有受控名称时配置 `serverName` |
| 401 Unauthorized | 无效/缺失 token | 核对 token Secret、cluster Secret 的更新时间；切勿复制 token 到日志 |
| 403 Forbidden | RBAC 拒绝 | `kubectl --kubeconfig target.kubeconfig auth can-i <verb> <resource> --as=system:serviceaccount:kube-system:argocd-manager` |
| `cluster add` 成功但 Application Unknown | controller 与 CLI 的网络/凭据路径不同 | `kubectl -n argocd logs statefulset/argocd-application-controller --since=10m` |

## 自测题

1. `caData`、`serverName`、`bearerToken` 分别解决什么？
<details markdown="1">
<summary>答案</summary>CA 验证服务端证书链；serverName 用于 SNI/证书名称匹配；token 提交 Kubernetes 身份。</details>

2. 从 Pod 内访问 `https://127.0.0.1:6443` 为什么常常错误？
<details markdown="1">
<summary>答案</summary>它指向 Pod 自己的网络命名空间，除非 API Server 就运行在该容器网络空间。</details>

3. token 有效但 `kubectl auth can-i` 为 no，应该改哪里？
<details markdown="1">
<summary>答案</summary>先检查目标集群该 ServiceAccount 的 Role/ClusterRole 与 Binding，而不是 CA。</details>

4. 删除控制面的 cluster Secret 后，目标集群 Deployment 是否自动被删除？
<details markdown="1">
<summary>答案</summary>不会；控制器失去连接描述，但目标对象与 RBAC/token 各自仍存在。</details>

## 延伸阅读与参考资料

以下均为撰写时实际打开的官方文档或固定源码：

- [Argo CD v3.5：声明式 cluster Secret](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/#clusters)
- [Argo CD v3.5：`argocd cluster add`](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/commands/argocd_cluster_add/)
- [v3.5.0 `cluster.go` 命令实现](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/cmd/argocd/commands/cluster.go)
- [v3.5.0 `types.go` 的 Cluster/TLS 字段](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/pkg/apis/application/v1alpha1/types.go)
- [v3.5.0 cluster Secret 数据库实现](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/db/cluster.go)
- [v3.5.0 ServiceAccount token 实现](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/clusterauth/clusterauth.go)
- [Kubernetes：认证](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Kubernetes：RBAC 授权](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Kubernetes：ServiceAccount](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Kubernetes：从 Pod 访问 API](https://kubernetes.io/docs/tasks/run-application/access-api-from-pod/)
- [kind 官方 Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)

## 下一篇预告

下一篇进入治理面：把 Argo CD RBAC、Kubernetes RBAC、AppProject、repository credential 与 apps-in-any-namespace 分层，找出每一道门只负责的问题。届时也会把集群连接成功与“有权部署”彻底分开验证。