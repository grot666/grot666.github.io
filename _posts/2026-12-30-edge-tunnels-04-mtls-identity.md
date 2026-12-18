---
layout: post
title: "边缘隧道 · 第4篇：frps 传输 mTLS、客户端身份与路由授权"
date: 2026-12-30
author: yucheng YAN
tags: ["FRP", "mTLS", "TLS", "identity", "edge-tunnels"]
series: "edge-tunnels"
series_title: "隧道与零信任连接——FRP、SNI、TLS 与边缘接入"
series_order: 4
description: "拆开 frps 传输层 mTLS 的证书验证、frpc 身份和 NewProxy 授权，避免把一张可信客户端证书误当作可创建任意路由的权限。"
---

## 学习目标

- 能说明 frps 与 frpc 传输层 TLS、应用 HTTPS TLS、Kubernetes API mTLS 是三条独立链路。
- 能配置 v0.61.x 的 frps 服务端证书与客户端 CA、frpc CA 与客户端证书私钥。
- 能区分“证书由谁签发”“证书对应谁”“这个身份能创建哪条 proxy”三个问题。
- 能设计 `NewProxy` 插件的路由授权检查，并通过 OpenSSL 验证 mTLS 的成功与拒绝路径。

## 前置知识

建议先读本系列第 1、2 篇，并完成[第 3 篇的 SNI 与 TLS 透传实验](/2026/12/29/edge-tunnels-03-https-sni.html)。相关阅读可从[系列索引](/series/edge-tunnels.html)、[Argo CD 外部集群连接](/2026/12/20/argocd-internals-02-external-clusters.html)和[Kubernetes 认证、RBAC 与准入](/2026/12/18/k8s-controller-07-rbac-admission.html)开始。本文固定以 FRP **v0.61.x** 源码解释语义，并核对 2026-12-18 的最新稳定版 **v0.72.1** 官方文档/源码。这里的“身份”既不是网页登录用户名，也不是自动获得管理员权限的凭据。

## 引子

单向 TLS 中，客户端验证服务器；mTLS 还要求服务器验证客户端提交的证书。若客户端证书已由企业 CA 签发，frps 确实知道“这个连接带来一张可信凭证”，但这只回答第一问。若同一 CA 给 Alice 和 Bob 都签发证书，frps 默认仍无法从“可信”推出“Alice 只能登记 alice.example.test”。证书验证、业务主体、可执行动作必须分别绑定。

## 正文

### frps 与 frpc 运输 TLS 的双向配置

v0.61.0 的 `pkg/transport/tls.go` 给出了明确语义：服务端一旦配置 `trustedCaFile`，便构造证书池并设置 `RequireAndVerifyClientCert`；客户端若同时配置 `certFile` 和 `keyFile`，才会在 TLS 握手中提供证书。客户端配置 `trustedCaFile` 时会用它验证 frps 证书并验证名称；该文件缺失时，这版实现为 `InsecureSkipVerify = true`。因此“启用传输 TLS”不自动等于验证 frps 身份，mTLS 配置也必须显式配齐 CA 与证书文件。

固定版本的配置形状如下，路径和名称需由实际 PKI 替换：

```toml
# frps.toml
bindPort = 7000
transport.tls.force = true
transport.tls.certFile = "/run/frp/frps.crt"
transport.tls.keyFile = "/run/frp/frps.key"
transport.tls.trustedCaFile = "/run/frp/client-ca.crt"
auth.token = "replace-from-secret-file"
```

```toml
# frpc.toml
serverAddr = "frps-address.example.test"
serverPort = 7000
transport.tls.enable = true
transport.tls.certFile = "/run/frp/worker.crt"
transport.tls.keyFile = "/run/frp/worker.key"
transport.tls.trustedCaFile = "/run/frp/frps-ca.crt"
transport.tls.serverName = "frps.example.test"
auth.token = "replace-from-secret-file"
```

frpc 证书和私钥必须是成对的 PEM；私钥只放在 frpc 主机并使用受限权限，不能把它复制进 frps 或日志。服务器证书的 SAN 需覆盖 `frps.example.test`，证书链必须由 `frps-ca.crt` 信任。frps 的 `client-ca.crt` 决定接受哪些客户端颁发机构。`force = true` 阻止 frps 接受非 TLS 的 frpc 传输；若只为 frps 配 `trustedCaFile`，这仍不是“只允许读取某个业务域”的授权。

v0.72.1 仍保留以上语义，但客户端传输 TLS 新增 `transport.tls.useSystemCa`：可用系统根和可选的 `trustedCaFile` 验证服务器。服务端仍不支持将该字段当作客户端信任来源。选用 0.72.1 时应按该版本官方字段表验证，而不能把旧版示例混入新功能。

### CA 验证与身份路由不是同一件事

一次连接可依次回答：

1. **链有效吗？** 客户端/服务端证书的 issuer、签名、有效期与用途是否通过；
2. **对端是预期名称吗？** frpc 检查 frps SAN；服务端若只配置客户端 CA，并不会自动匹配 FRP `user`；
3. **这个证书代表哪个主体？** 需要 PKI 流程给证书 CN/SAN/组织属性定义稳定含义，并安全映射到部署者身份；
4. **这个主体能做什么？** `auth.token`/OIDC、FRP 用户、proxy 元数据和服务端授权策略分别作判断。

CA 只签发少数客户端时，可以把其信任面看作粗粒度准入；同一 CA 签出的 `alice`、`bob` 仍都通过。若目标是“一客户端只能建自己的域名、端口或 proxy 类型”，还要在 FRP 路由登记阶段执行显式策略，而不是只缩小网络位置或增加更多证书字段。

### `NewProxy` 是合适的策略挂点

frps 的 HTTP server plugin 支持 `NewProxy`。frpc 请求创建 proxy 时，插件请求体包含 `user`、`user.metas`、`proxy_name`、`proxy_type`、`custom_domains`、`subdomain`、端口和 proxy `metas` 等；插件可返回 `reject: true`、保持内容，或返回修改后的内容。固定 v0.61.0 文档给出的服务端形状是：

```toml
[[httpPlugins]]
name = "route-policy"
addr = "127.0.0.1:9001"
path = "/handler"
ops = ["NewProxy"]
```

例如授权服务可以把经过独立认证的 `user` 映射到域名所有权集合，拒绝用户声明 `*.example.test`、非白名单端口或不允许的 proxy 类型。它必须对 frps 提供的整个 `NewProxy` 内容做服务端校验，而不能信任请求里任意 `metas.owner` 自报身份。证书主体若要参与此决策，应由受控组件把“已验证证书主体”可靠绑定到 FRP 登录身份后再送入策略；不要依赖客户端拼接一个可伪造字段。

插件是 FRP server 的扩展点，不负责加密其自身到 frps 的连接。若 `addr` 使用 HTTPS，应单独配置其 TLS 验证；若插件返回失败，按照固定文档设置拒绝结果，并将请求 ID、主体、proxy 名、域名和决定原因写入审计日志。授权不通过就不登记路由。

### 把证书属性安全地绑定到 FRP 主体

证书本身只是签发机构对一组属性和公钥的签名陈述，真正的主体设计从证书模板开始。例如给每个 frpc 实例签发稳定的唯一 ID，而不是只签同一个 `CN=frpc`；在证书 profile 中限定 clientAuth 用途、短有效期、密钥算法和颁发对象。Common Name 长期存在可读性价值，但应用协议不应默认假定它唯一，也不应让任意 Organizational Unit 或自报 metadata 代替签发流程。生产映射通常由服务端的受控组件提取已验证客户端证书属性，再把它映射到固定租户或工作负载 ID。

映射完成还不够，登录消息里的 FRP `user`、token/OIDC 身份以及代理请求元数据可能来自多个步骤。若 Alice 有效证书后还能把 `user=bob` 发给 frps，授权服务就必须知道这两个身份由谁保证相等；仅依靠 `user` 字段做白名单属于信任客户端自述。安全方案要么让 frps 的身份层直接覆盖/派生 user，要么让策略组件查询一次成功完成 mTLS 后的证书主体，再与令牌主体组合校验。任何不匹配都应拒绝登录或 `NewProxy`，不要在失败时退回到“只验证 CA”的匿名模式。

证书撤销也需要提前设计。短期证书降低泄露窗口，但不能替代事故响应；证书私钥一旦出现在日志、镜像或共享目录，应立即撤销并重新签发。FRP 固定源码通过本地 CA 文件验证链，不等于自动读取所有组织的 CRL/OCSP/资格状态。若运维需求要求即时撤销，应使用可维护的发行与分发流程，或者由额外身份/策略组件检查撤销状态。不能仅删除 frpc 机器上的证书就认为已撤销，因为已经复制出去的私钥仍可能提交握手。

### 最小授权规则与负向测试

一个 `NewProxy` 策略至少应做五项检查：主体与证书映射匹配；proxy 类型在允许集合；`customDomains` 或 subdomain 完整落入主体所有范围；远程端口不越出保留区；代理名称、元数据和变更次数满足约束。HTTPS 域名应按完整域名比较，不要用未经规范化的简单前缀，例如 `team.example.test.evil.invalid` 不应匹配 `team.example.test`。端口范围也应在服务端检查，客户端本地端口不是授权信号。

每增加一条 allow 规则，都要保留对应的拒绝测试：Alice 请求 Bob 的域、同主体改成未允许的 TCP 类型、同域请求不同端口、无客户端证书、证书过期、以及证书有效但 proxy 名冲突。只测“合法配置启动成功”会漏掉策略和认证的半成品。上线前还要检查插件超时和失败策略；如果策略服务不可用时选择放行，mTLS 的强度会在依赖组件故障时退化。通常应选择拒绝新登记、保留必要的既有连接行为，并同时生成可告警的错误。

审计事件最好记录证书 subject/指纹、FRP user、proxy 名、路由键、策略结果和拒绝原因，但不得记录客户端私钥、完整 token 或证书链中的无关敏感属性。记录指纹能关联轮换前后的连接，避免多个同名 CN 造成日志混淆。证书轮换后，应先用新旧两组凭据分别做握手和一个 `NewProxy` 冒烟测试，再逐步移除旧信任，最后确认过期旧证书不再通过。

### 三种 mTLS 的职责不能串线

frpc↔frps 传输 mTLS 保护隧道控制面；访问者↔业务服务 mTLS 保护业务连接，证书可能来自完全不同 CA；Kubernetes API Server mTLS/客户端证书认证则发生在 kubeconfig 或工作负载调用 API 的那一段。开启前者不会使后两者自动拥有客户端证书，也不会替代应用 token、OIDC 或 Kubernetes RBAC。FRP HTTPS 类型若透传，业务应用仍负责终止和验证业务 mTLS；若用转换插件，需重新设计谁持有业务私钥和谁检查客户端证书。

## 动手实验

实验用一个 CA 签发 frps、Alice、Bob 证书。`s_server` 只模拟 frps 的“要求且验证客户端证书”开关，因此 Alice 和 Bob 都会通过；后半部分说明为什么还要额外授权。

{% raw %}
```bash
set -eu
LAB="$HOME/edge-tunnels-04-lab"
mkdir -p "$LAB"
cd "$LAB"
openssl req -x509 -newkey rsa:2048 -nodes -days 2 \
  -keyout ca.key -out ca.crt -subj "/CN=Edge Test CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
openssl req -newkey rsa:2048 -nodes -keyout frps.key -out frps.csr \
  -subj "/CN=frps.example.test"
printf '%s\n' \
  'subjectAltName=DNS:frps.example.test' \
  'extendedKeyUsage=serverAuth' > server.ext
openssl x509 -req -in frps.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out frps.crt -days 2 -extfile server.ext
for ID in alice bob; do
  openssl req -newkey rsa:2048 -nodes -keyout "$ID.key" -out "$ID.csr" -subj "/CN=$ID"
  printf '%s\n' 'extendedKeyUsage=clientAuth' > "$ID.ext"
  openssl x509 -req -in "$ID.csr" -CA ca.crt -CAkey ca.key -CAcreateserial \
    -out "$ID.crt" -days 2 -extfile "$ID.ext"
done
openssl verify -CAfile ca.crt frps.crt alice.crt bob.crt
openssl s_server -accept 127.0.0.1:9443 -cert frps.crt -key frps.key \
  -Verify 1 -verifyCAfile ca.crt -www >server.log 2>&1 &
SERVER_PID=$!
trap 'kill "$SERVER_PID" 2>/dev/null || true' EXIT
sleep 1
```
{% endraw %}

**预期输出：** 三个 PEM 文件都以 `: OK` 结束。分别使用 Alice 与 Bob 证书连接：

{% raw %}
```bash
for ID in alice bob; do
  echo "=== $ID ==="
  printf 'GET / HTTP/1.0\r\n\r\n' | \
    openssl s_client -connect 127.0.0.1:9443 -servername frps.example.test \
      -CAfile ca.crt -verify_return_error \
      -cert "$ID.crt" -key "$ID.key" 2>&1 | grep -E 'Verification: OK|HTTP/1.0 200'
done
```
{% endraw %}

**预期：** 两个身份都出现 `Verification: OK` 和 `HTTP/1.0 200`。这正是 CA-only 的边界：Bob 的证书有效，所以握手不会知道“Bob 不得冒充 Alice”。再不给证书，验证客户端要求生效：

```bash
set +e
openssl s_client -connect 127.0.0.1:9443 -servername frps.example.test \
  -CAfile ca.crt -verify_return_error -brief </dev/null 2>no-cert.err
STATUS=$?
set -e
cat no-cert.err
test "$STATUS" -ne 0
```

**预期：** 非零状态，OpenSSL 3 的常见片段是 `peer did not return a certificate` 或 TLS alert。最后检查服务端日志中客户端 subject，随后清理：

```bash
grep 'Client certificate' server.log || true
kill "$SERVER_PID"
wait "$SERVER_PID" 2>/dev/null || true
trap - EXIT
cd "$HOME"
rm -rf "$LAB"
```

实验仅建立证书身份，没有实现路由策略。生产中应同时把主体映射固定在服务端，令 `NewProxy` 对域名、端口和类型做拒绝测试；同时轮换 CA、撤销受损证书并保护私钥目录。

## 常见误区与排障

| 现象 | 原因层 | 处理 |
|---|---|---|
| frpc 报 unknown authority | `trustedCaFile` 不是签 frps 证书的信任锚，或链缺中间证书 | 校验证书 issuer/subject、SAN 和完整 chain |
| frpc 服务器名称不匹配 | `serverName` 与 frps SAN 不一致 | 设置为控制连接中实际验证名，不要写业务 SNI |
| frps 要求 client certificate | frpc 未配 `certFile`/`keyFile`，或文件权限/配对错误 | 只在 frpc 安装受限私钥，用同一对证书验证 |
| Alice 与 Bob 都能建 proxy | mTLS 只证明双方持有由同一 CA 签发的有效证书 | 在 `NewProxy` 做主体到域名/端口/类型的 allow-list |
| 访问者业务请求仍匿名 | 只启用了 frpc↔frps 传输 mTLS | 在应用层独立配置认证，或使用业务 TLS mTLS |
| Kubernetes `401/403` | Kubernetes 身份认证或 RBAC，非隧道 mTLS | 分别查看 API Server 凭证、RBAC，再看隧道日志 |

## 自测题

<details markdown="1">
<summary>1. 为什么“由企业 CA 签发的客户端证书”不能直接等价于路由权限？</summary>

答案：它只建立持证者链可信；CA 不自动定义该主体能登记哪些 proxy。仍需稳定主体映射和动作授权。
</details>
<details markdown="1">
<summary>2. v0.61.x 中省略 frpc `trustedCaFile` 有何风险？</summary>

答案：固定源码会关闭服务器证书验证（跳过验证），握手可加密，但客户端无法可靠确认自己连接到的是预期 frps。
</details>
<details markdown="1">
<summary>3. `NewProxy` 插件应拿哪些字段做授权？</summary>

答案：可检查服务端认证后的 user、proxy 类型、custom_domains、subdomain、端口和可信元数据；不能把客户端任意自报的 owner 直接当身份。
</details>
<details markdown="1">
<summary>4. FRP 传输 mTLS 是否覆盖应用流量身份？</summary>

答案：只覆盖 frpc 与 frps 传输关系。HTTPS 透传时，访问者到应用的 TLS/认证仍由应用完成；Kubernetes API 认证与 RBAC 也完全独立。
</details>

## 延伸阅读与参考资料

- [FRP Authentication（v0.72.1 当前文档）](https://gofrp.org/en/docs/features/common/authentication/)
- [FRP Client Configuration（v0.72.1 当前文档）](https://gofrp.org/en/docs/reference/client-configures/)
- [v0.72.1 `pkg/transport/tls.go`](https://github.com/fatedier/frp/blob/v0.72.1/pkg/transport/tls.go)
- [v0.61.0 `pkg/transport/tls.go`](https://github.com/fatedier/frp/blob/v0.61.0/pkg/transport/tls.go)
- [v0.61.0 `frps_full_example.toml`](https://github.com/fatedier/frp/blob/v0.61.0/conf/frps_full_example.toml)
- [v0.61.0 Server Plugin / `NewProxy`](https://github.com/fatedier/frp/blob/v0.61.0/doc/server_plugin.md)
- [OpenSSL `s_server`](https://docs.openssl.org/3.0/man1/openssl-s_server/)

## 下一篇预告

下一篇从单条证书化隧道回到系统设计：为 edge ingress 组合 DNS、FRP、反向代理、应用认证、审计和限流，并制定证书轮换、服务不可用与撤销演练，判断“端到端加密”之外还缺哪些授权边界。
