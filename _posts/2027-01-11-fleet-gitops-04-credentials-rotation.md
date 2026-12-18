---
layout: post
title: "Fleet 规模的 GitOps——边缘集群与控制面工程 · 第4篇：凭证生命周期、轮换与撤销"
date: 2027-01-11
author: yucheng YAN
tags: ["fleet-gitops", "GitOps", "credentials", "TokenRequest", "rotation", "least privilege"]
series: "fleet-gitops"
series_title: "Fleet 规模的 GitOps——边缘集群与控制面工程"
series_order: 4
description: "把舰队凭证拆成注册、短期令牌、TLS 信任、分发、轮换、撤销与紧急恢复，给每个阶段设置最小权限和可证明的影响半径。"
---

## 学习目标

- 说清 cluster Secret、ServiceAccount 身份、bearer token、CA、server 证书和 RBAC 各自解决的问题。
- 用 TokenRequest 创建带 audience 与 expiration 约束的短期凭据，并验证它不是任意重命名的“永久 Secret”。
- 区分普通 server 证书轮换与 CA 轮换；为新旧 CA 的重叠期和受控回滚设置验收门。
- 设计注册、密钥分发、轮换、撤销和 break-glass 五个状态，记录每一步的操作者、时间、对象与 blast radius。
- 在一次性 kind 集群中安全地模拟 client token 撤销、错误 audience 和错误 CA，并证明恢复路径不需要扩大权限。
- 为每个集群写出最小 namespace、资源、verb 和是否允许非命名空间资源的权限清单。

## 前置知识

需要了解 kubeconfig、Kubernetes ServiceAccount、JWT audience、x509 CA/SAN、Role/RoleBinding 与 ClusterRole。连接方固定 **Argo CD v3.5.x**，源码结论固定到 `v3.5.0`；目标 apiserver 基线为 **Kubernetes 1.36 或 1.37**。不同配置发行版可以回调 TokenRequest 的实际 `expirationTimestamp`、固定 audience、CA 文件位置和 RBAC，需要在实验输出中确认，不能仅凭客户端输入推断。

WSL/kind 实验只使用可销毁的 `management` 与 `target` 集群。所有 token 只以环境变量或受限 Secret 文件保存，不能写进命令历史、文章日志、Git 或 CI 输出；示例均以摘要、退出码和 `TokenReview` 结果作为证据。生产轮换必须经过真实 Secret 管理器、审计和双人审批，不使用本文的 shell 环境变量模型。

## 引子

“客户端能连接 Kubernetes”混合了四个事实：网络能到 server；客户端信任了服务端证书；API 认证器接受了客户端身份；授权器允许该动作。只把它们包装成“集群凭证”会导致一次错误做太多事：token 过期时重建 CA，证书名不匹配时给 ServiceAccount 加权限，泄露发生时删除整个集群 Secret。

舰队的风险不是某把 token 是否足够长，而是失窃后它能访问多少集群、多久、做什么动作、是否能自行获得更多权限，以及撤销后能否证明。生命周期必须从“凭证需求”开始，而不是从“怎样方便存一份 kubeconfig”开始。

## 正文

### 1. 先建立凭证清单，再建立连接

一条 Argo CD external cluster Secret 至少包括目标 `server` 与 `config` 中的 bearer token/TLS 配置。v3.5.0 的固定 `util/clusterauth/clusterauth.go` 负责在目标创建或获取 ServiceAccount、RBAC 和 token，随后 CLI 将其注册到控制面；固定源码见 [v3.5.0 `clusterauth.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/clusterauth/clusterauth.go)。cluster Secret 的结构不代表下面一定拥有静态、永久权限；也不能把 `name` 当成身份。

维护清单时把每项凭据拆成：

| 层 | 需要保护的材料 | 可信结论 |
|---|---|---|
| Transport | `server`、CA bundle、SNI/SAN name | 客户端连接到预期 apiserver |
| Authentication | bound token 或 client cert | apiserver 将连接映射为某主体 |
| Authorization | Role、ClusterRole、Binding | 主体只能执行列举的 verb/resource |
| Storage | cluster Secret、密钥管理器、备份 | 谁可读取、复制、还原和审计 |
| Lifecycle | notBefore/notAfter、owner、rotation、revocation | 何时过期、由谁轮换、怎样收回 |

注册前用目标集群名、endpoint 指纹、CA 指纹、ServiceAccount UID/audience、所需 verbs 和 revoked-at 字段生成登记记录。不要以 Secret 的 metadata name 代替 server 或 SA UID。注册成功只证明那一次连接；还要分别验收 discovery、list/watch、目标 Application 同步和拒绝测试。

### 2. TokenRequest 的短期身份优于万能永久 token

Kubernetes ServiceAccount 是进程身份，token 是该身份在一段时间、一个受众下的凭据。Kubernetes 官方说明：Pod 投射的 bound token 由 TokenRequest API 获取，包含对象绑定和时间戳；`kubectl create token` 也调用 TokenRequest 机制。请求中的 `--duration` 与 `--audience` 是约束输入，apiserver 可能缩短有效期并返回实际 `expirationTimestamp`，因此验收必须读取响应而不是只看命令行。

短期 token 的好处是暴露窗口有限，旋转能通过 issuing 新请求逐步迁移；缺点是控制面必须在到期前自动刷新并处理单一刷新失败。长期 token 安装简单，却把一次泄露的可利用时间拉长，撤销也常需删除对象或改签名配置。更短并非永远更好：若 10 分钟 token 的轮换系统每 9 分钟才重试，随机中断会直接制造 outage；应给轮换、重试与失败告警留出足够间隔。

建议把 Argo CD 管理面、Git 仓库、镜像仓库、agent channel 和用户登录分别建身份。控制面连接 token 的 audience 必须专用于 Kubernetes API；不要让同一 token 被其他服务接受。Token 中的 `sub`、SA UID、namespace 和 groups 属于认证事实，RBAC 再决定动作。若 audience 或 signature 验证失败，表现是认证失败，不能通过添加 ClusterRole 修复。

### 3. 少权限不是少一个 verb，而是限制完整影响面

先从实际工作负载资源列出 GET/LIST/WATCH、CREATE/PATCH/UPDATE/DELETE，再按 namespace 缩小。只观察 Git 状态时，读权限可能已经足够；实施 sync 时才引入写动作。跨 namespace Application 或 CRD 需要特别审计。`*`、`cluster-admin` 和整个 `apiGroups/resources` 通配符会让未来新增资源自动进入 blast radius，应视为明确风险例外，而非临时便捷。

Argo CD cluster auth 需要访问目标 API 的仓库清单资源，也可能读取 CRD、Namespace 或其他同步类型；不要照搬一个模板。对每个集群生成 SSAR 或 `kubectl auth can-i --as=system:serviceaccount:...` 的允许与拒绝证据。至少保存三类负样例：未托管 namespace 禁止、Secret 读取禁止、ClusterRole 修改禁止。若 GitOps 只同步 namespaced Deployment，cluster Secret 身份通常没有理由拥有所有 namespace 的 Secret 和 RBAC。

还要区分 ServiceAccount 权限与控制平面权限。任何能读取 Argo CD namespace 中 cluster Secret 的人，都可能拿到 token；UI 上“不能同步”不代表无法从后端读取凭据。为 cluster Secret、Git credential、备份和密钥管理器建立独立 RBAC、审计与 TTL。集中式控制面保存多集群凭据时，一次控制面入侵的影响面是所有当前有效 token 的并集；按集群独立 SA、audience、到期时间与撤销记录，可以把恢复切小。

### 4. 注册是双向门，不是复制 kubeconfig

安全注册至少包含六步：批准目标 scope；在目标创建专用 SA 与最小 Binding；通过 TokenRequest 获取短期 token；从受信来源取得 server 与 CA；在控制面写入加密 Secret；验证能力与撤销。若通过 bootstrap credential 注册，bootstrap 身份必须在迁移后失效，不能永久保留“紧急便利账户”。

注册过程要避免把管理员 kubeconfig 作为产物。管理员上下文通常同时包含过宽权限、个人客户证书、多个 endpoint 和较长生命周期。Argo CD 只需要目标连接，不需要操作者的其他 context。写入 cluster Secret 前先校验 `server`、CA/SAN、token audience 和 SA UID；写入后立刻用新身份做拒绝测试，并记录 cluster Secret 的 resourceVersion。

分发采用“控制面拉取密文、目标请求 token、操作者只审批”比“聊天或工单发送 kubeconfig”更安全。密钥从源到目的应有应用层加密、最少读取权限和传输审计；若必须经过 Git，不能存明文，只存引用及可审计的更新。缓存或备份保留已撤销旧 token 的历史份仍属于敏感数据，备份保留期也应纳入生命周期。

### 5. server 证书轮换与 CA 轮换是两种事故

服务端证书仅轮换 leaf/cert 时，CA 与验证根通常不变。客户端仍可用既有 `caData` 验证新证书，但 server URL 主机必须继续落在新证书 SAN；若同时改变 DNS 名或 SNI，则控制面的 `serverName` 和 ingress 路由也要兼容。Kubernetes `kubeadm` 官方说明，升级时可帮助更新客户端证书，apiserver 等长期证书也有各自 renew 流程；不能把 `kubeadm certs renew` 的一次成功写成 CA 已轮换。

CA rotation 影响所有客户端。安全顺序通常是生成并分发新 CA、让服务端链和信任 bundle 支持重叠、逐步切换客户端、确认全部集群新连接、移除旧 CA、最后撤销旧叶证。若直接把旧 CA 从所有 Secret 删除，离线或未升级的控制器会永久失联。重叠期虽方便回滚，也会延长旧信任接受窗口，因此必须有明确截止时间和清单。

无论 leaf 还是 CA 轮换，监控证书剩余有效期只是第一层。还要告警下一次计划轮换的日期、控制面 Secret 指纹、SNI/SAN、连接错误。轮换后跑一次脱敏的 TLS probe 与一次 Kubernetes discovery；只看证书 `notAfter` 无法证明实际 endpoint 提供的新证书和 controller 使用的新 CA 一致。

### 6. 撤销、轮换与 break-glass 要可演练

revocation 的基本问题是“认证器何时拒绝旧材料”。短期 bearer token 要么等待到期，要么通过删除其绑定 ServiceAccount、改变 issuer/signing key 等机制提前失效；具体时间取决于实施。删除 apiserver 中另一个同名 Secret 并不必然吊销 bound token。client certificate 一旦签发，API Server 通常依赖短有效期和 CA 信任边界，并非查询一个集中在线列表；要预设提前过期或 CA 切换。

标准轮换采用双版本：`new` 写入并验证；应用切换；观测双线；旧版本过期或确认未再使用后撤销。若先撤销旧材料再发现新材料未被读取，恢复窗口会扩大。撤销时还要删除控制面 Secret 的旧副本、密钥管理器旧版本和不再需要的备份；只改正在使用的对象不足以结束可利用性。

break-glass 不是把 cluster-admin token 永久放在共享仓库。应使用独立 audience、短 TTL、单集群范围、二次审批与强制审计的身份。触发条件可包含“凭据轮换卡住、Fleet 控制面失效或大规模 outage”，但不得包含“普通同步失败”。紧急凭据创建后应立即设置 owner 和到期时间；事件后自动撤销 SA、Binding 和所有缓存，随后复盘实际 verb、资源、时长与控制器错误。

Blast radius 文档应同时写主体、动作与时间。一个凭据能访问 100 个 namespace 一小时，与访问一个 namespace 10 分钟的风险不同；同一 ServiceAccount 被五个控制器共享，也意味着其中任一组件泄露会越过本来可隔离的边界。可证明的目标是：泄露一份短期 token 时，自动化只需撤销一个 SA/身份，等待有限 TTL，并验证被影响集群不再接受它。

## 动手实验

实验仅用于一次性 `target`。先创建单 namespace 的 ServiceAccount、受限 Role 和一个错误 audience 的对照。`--duration` 是请求值，`expirationTimestamp` 才是实际结果。

```bash
set -euo pipefail
NS=fleet-demo
SA=fleet-controller
AUD=api-fleet.example
kubectl --context target create ns "$NS"
kubectl --context target -n "$NS" create serviceaccount "$SA"
kubectl --context target -n "$NS" create role gitops-limited \
  --verb=get,list,watch --resource=deployments,pods
kubectl --context target -n "$NS" create rolebinding gitops-limited \
  --role=gitops-limited --serviceaccount="$NS:$SA"
TOKEN=$(kubectl --context target create token "$SA" -n "$NS" \
  --duration=20m --audience="$AUD")
printf '%s' "$TOKEN" | sha256sum | cut -d' ' -f1
TOKEN_REVIEW=$(printf '%s' "$TOKEN" | base64 -w0)
kubectl --context target create -f - <<EOF
apiVersion: authentication.k8s.io/v1
kind: TokenReview
spec:
  token: $TOKEN
  audiences: [$AUD]
EOF
```

上面的 `TokenReview` 应返回对应 `system:serviceaccount:$NS:$SA` 且 `authenticated: true`。若 apiserver 没有配置为接受该 audience，会失败；不要绕过为 `all`。用相同 token 的错误 audience 做负对照时应为 `false`：

```bash
kubectl --context target create -f - <<EOF
apiVersion: authentication.k8s.io/v1
kind: TokenReview
spec:
  token: $TOKEN
  audiences: [wrong.example]
EOF
```

### 模拟连接撤销

删除 bound token 的 ServiceAccount 后，重新创建同名 SA 的 UID 会变化，旧 token 不应因名称相同而恢复。此操作只在 disposable kind 执行：

```bash
UID_BEFORE=$(kubectl --context target -n "$NS" get sa "$SA" -o jsonpath='{.metadata.uid}')
kubectl --context target -n "$NS" delete sa "$SA"
kubectl --context target -n "$NS" create sa "$SA"
UID_AFTER=$(kubectl --context target -n "$NS" get sa "$SA" -o jsonpath='{.metadata.uid}')
test "$UID_BEFORE" != "$UID_AFTER"
kubectl --context target create -f - <<EOF
apiVersion: authentication.k8s.io/v1
kind: TokenReview
spec:
  token: $TOKEN
  audiences: [$AUD]
EOF
unset TOKEN TOKEN_REVIEW UID_BEFORE UID_AFTER
```

**预期**：旧 token 的 `TokenReview` 不再被认证，UID 也不同。测试环境必须随后重建 Binding，因为删除 ServiceAccount 不删除 RoleBinding，但新对象需要重新取得 token。不要用生产现场删除身份来学习。

### 安全模拟证书过期与错误信任

不必改动 kind apiserver 的真实 CA。下面用 OpenSSL 在 WSL 的当前目录生成一张已经过期的 leaf 证书，验证客户端在当前时钟下拒绝它；私钥和证书只存在于实验目录。

```bash
export LAB="$PWD/fleet-cert-expiry-lab"
mkdir -p "$LAB"
cd "$LAB"
touch index.txt
echo 1000 > serial
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout ca.key -out ca.crt -subj '/CN=fleet-lab-ca' >/dev/null 2>&1
openssl req -new -newkey rsa:2048 -nodes \
  -keyout server.key -out server.csr -subj '/CN=api.fleet.example.invalid' >/dev/null 2>&1
cat > ca.cnf <<'EOF'
[ca]
default_ca = CA_default
[CA_default]
database = $ENV::LAB/index.txt
new_certs_dir = $ENV::LAB
certificate = $ENV::LAB/ca.crt
private_key = $ENV::LAB/ca.key
serial = $ENV::LAB/serial
default_md = sha256
policy = policy_any
[policy_any]
commonName = supplied
[server]
basicConstraints = CA:false
keyUsage = digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
EOF
openssl ca -batch -config ca.cnf -extensions server \
  -startdate 20250101000000Z -enddate 20250102000000Z \
  -in server.csr -out expired-server.crt >/dev/null 2>&1
if openssl verify -CAfile ca.crt expired-server.crt; then
  echo 'unexpected: expired certificate accepted' >&2; exit 1
else
  echo 'expected: x509 certificate has expired'
fi
openssl x509 -in expired-server.crt -noout -dates -subject
```

预期的 `openssl verify` 失败足以证明系统时间、`notAfter` 和客户端验证共同构成证书有效性；增加 RBAC 无法修复。再用另一份不包含该 CA 的自签证书作为 `CAfile`，可得到 `certificate signed by unknown authority` 的独立负对照。

这只模拟 leaf 过期，不模拟真实 CA rotation。生产 CA 轮换必须先建立 old+new overlap bundle，再分批替换客户端；无法回滚、没有证书清单或存在离线集群时，不应删除旧 CA。清理实验目录并删除一次性 kind 集群：

```bash
cd ..
rm -rf "$LAB"
kind delete cluster --name target 2>/dev/null || true
kind delete cluster --name management 2>/dev/null || true
unset LAB
```

## 常见误区与排障

| 现象 | 先判断 | 下一步 | 禁止动作 |
|---|---|---|---|
| `x509 unknown authority` | CA/证书链是否来自目标 | 核对 CA 指纹、server chain、serverName/SAN | 给 SA 添加 cluster-admin |
| 401 | token、issuer、audience、signature、绑定对象、expiry | 做脱敏 TokenReview，申请新 token，核对时钟 | 把 token 贴到工单或日志 |
| 403 | 认证已通过但 RBAC 不允许 | 对准确 verb/resource/namespace 做 can-i | 改为 `*` 通配符试验 |
| TokenReview 仍有效，controller 失败 | server、TLS、缓存、Secret 读取、audience 配置 | 分层比较 controller 与测试客户端 | 直接删除目标 Deployment |
| 轮换 leaf 后失败 | SAN、SNI、endpoint 是否变化 | 对新证书做 SAN/CA 验证 | 立即切换 CA 或降级 TLS |
| 旧 token 可继续使用 | 是否是 bound token、SA/UID 是否被撤销、TTL | 确认发行者/认证器行为和剩余有效期 | 误以为删除 Secret 必然撤销 |
| break-glass 后仍有权限 | Binding、group、cluster role 聚合、外部身份 | 删除独立 SA/Binding；审计 verbs；检查所有副本 | 只删除 UI 登录会话 |

## 自测题

1. 为什么 `kubectl create token --duration=24h` 不能保证 token 真正存活 24 小时？
<details markdown="1"><summary>答案</summary>apiserver 可缩短请求期限，必须以响应 TokenRequest 的 `expirationTimestamp` 为实际门槛。</details>

2. CA、serverName 和 bearer token 分别证明什么？
<details markdown="1"><summary>答案</summary>CA 验证服务端证书链，serverName/SAN 验证服务端名称，token 把客户端认证为身份；三者互不替代。</details>

3. 为什么删除 cluster Secret 不等于吊销 token？
<details markdown="1"><summary>答案</summary>它只删除控制面的连接描述；目标 apiserver 是否接受 token 由认证器、绑定对象和有效期决定。</details>

4. 最小可恢复 blast radius 应写成什么格式？
<details markdown="1"><summary>答案</summary>主体、集群/namespace、允许的 verb/resource、最长有效时间、撤销机制、备份副本与验证命令，不能只写“权限最小”。</details>

## 延伸阅读与参考资料

以下均为撰写时实际打开的官方文档或固定源码，不引用移动分支：

- [Kubernetes：管理 Service Accounts、TokenRequest 与 bound token](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/#bound-service-account-token-volume)
- [Kubernetes：ServiceAccount 任务与 `kubectl create token`](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [Kubernetes：RBAC 与最小授权](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Kubernetes：kubeadm 证书管理](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/#certificate-management-with-kubeadm)
- [Kubernetes：认证、audience 与身份链](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Argo CD v3.5：声明式 cluster Secret](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/#clusters)
- [Argo CD v3.5.0 固定 `clusterauth.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/clusterauth/clusterauth.go)

## 下一篇预告

下一篇从单个凭据扩大到 fleet 级对象生成，研究 ApplicationSet 的输入基数、稳定名称、删除语义、selector 与分批窗口，防止一次小改动跨过 blast radius 门槛。
