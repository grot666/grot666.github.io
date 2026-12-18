---
layout: post
title: "边缘隧道 · 第3篇：HTTPS 代理、SNI 路由与 TLS 透传"
date: 2026-12-29
author: yucheng YAN
tags: ["FRP", "HTTPS", "SNI", "TLS", "edge-tunnels"]
series: "edge-tunnels"
series_title: "隧道与零信任连接——FRP、SNI、TLS 与边缘接入"
series_order: 3
description: "用 ClientHello、路由名、证书 SAN 与 HTTP Host 四个坐标，解释 FRP HTTPS 代理为什么只需读取 SNI，却能保留端到端 TLS。"
---

## 学习目标

- 能说明 FRP `https` 代理在何处读取 SNI，以及流量为何仍是 TLS 透传。
- 能区分 `customDomains`/`subdomain` 的路由名、证书 SAN、frpc 传输层 `serverName` 和 HTTP `Host`。
- 能判断证书链、名称验证、SNI 路由中哪一项导致连接失败。
- 能用 OpenSSL 在 WSL 中复现“相同端口、不同名称”的观察，并解释 curl 的解析参数。

## 前置知识

建议先读本系列前两篇，建立“控制连接、工作连接和用户连接”分层；也可先阅读[《隧道与零信任连接》系列索引](/series/edge-tunnels.html)、[Kubernetes 控制器的对象模型](/2026/12/18/k8s-controller-02-object-model-watch.html)以及[Argo CD 外部集群的 TLS 分层](/2026/12/20/argocd-internals-02-external-clusters.html)。你需要知道 DNS 只负责把名称变成地址，不负责证明站点身份；浏览器或命令行工具还会验证证书链和名称。本文以 FRP **v0.61.x 的固定源码**为基线，并同时核对发布当日的最新稳定版 **v0.72.1** 文档；不把两种 TLS 通道混成一个配置对象。

## 引子

一个公网地址只开放 443，却要把 `api.example.test` 和 `web.example.test` 分流到两个内网服务。如果边缘代理终止 TLS，它就必须拿到私钥并能解密 HTTP；如果只依据 IP，则两个域名落在同一个地址上无法区分。HTTPS 代理的办法是只读取 TLS ClientHello 中的 SNI，选择已经登记的工作连接，再原样把后续加密字节转给目标。于是“能路由”不等于“能认证”：路由器只识别名字，目标证书才向客户端证明服务身份。

## 正文

### SNI 是路由线索，不是证书或 Host

TLS 客户端通常在 ClientHello 的 `server_name` 扩展中发送目标 DNS 名。v0.61.0 的 `pkg/util/vhost/https.go` 读取 `clientHello.ServerName`，把它作为 `Host` 路由键；随后 FRP 的 HTTPS listener 把连接交给对应 proxy。注意，这里的 `Host` 是源码内部的键名，读取内容并不是已解密的 HTTP Host 字段。

因此应分别建立四个值：

| 值 | 产生位置 | 作用 |
|---|---|---|
| SNI | 访问者 TLS ClientHello | frps 为 HTTPS proxy 选路 |
| 证书 SAN/CN | 后端提供的证书链 | 客户端验证服务端身份；现代名称检查使用 SAN |
| HTTP Host / `:authority` | TLS 解密后的请求 | 应用层虚拟主机，与 SNI 不必字符串相同 |
| frpc `transport.tls.serverName` | frpc 到 frps 的控制/工作传输 TLS | 验证 frps 证书，并通常作为该握手的 SNI |

浏览器一般让 SNI 与 URL 主机名一致，curl 也会从 URL 推导；反向代理可能刻意改写 HTTP Host，但不会因此改变先前 ClientHello 的 SNI。

### `customDomains`、证书 SAN 和名称检查要对齐

v0.61.0 中，HTTPS proxy 的有效路由名来自 `customDomains`；若使用 `subdomain`，路由名是 `subdomain + "." + subDomainHost`。下面是固定版本支持的最小形状：

```toml
# frps.toml
bindPort = 7000
vhostHTTPSPort = 443
```

```toml
# frpc.toml
serverAddr = "frps-address.example.test"
serverPort = 7000

[[proxies]]
name = "web"
type = "https"
localIP = "127.0.0.1"
localPort = 9443
customDomains = ["app.example.test"]
```

访问 `https://app.example.test` 时，SNI 必须命中 `app.example.test`，证书至少覆盖同名 SAN，frpc 必须把本地 9443 指向真正提供这张证书的服务。客户端用 CA 验证 `leaf → intermediates → root`；发送侧通常把 leaf 及必要中间证书放在服务器证书文件，根 CA 不需要随每次握手重传。缺少中间证书会表现为“无法建立证书链”，而不是 SNI 路由错误。

如果业务通过 URL 别名访问，别名也必须出现在路由登记、证书 SAN 和客户端实际 URL 中；将 DNS CNAME 指向入口只改变解析结果，不会自动给别名增加 SAN。测试每个公开名称时，至少分别验证一次错误端口、错误 SNI 和错误信任 CA，防止健康检查只覆盖了“网络和 DNS”。这样才能定位不同故障层。
`frps-address.example.test` 则是另一条连接。若 frpc 与 frps 也启用 TLS，`transport.tls.serverName` 默认回退为 `serverAddr`，也可显式覆盖为 frps 证书中的 DNS SAN。它必须与 frps 端点一致，而不是写 `app.example.test`；后者属于用户 HTTPS 请求，完全不参与 frpc 登入握手。

### 一次 HTTPS 请求经过哪些名字

从访问者视角，顺序可以写成七步。第一步是客户端解析业务 DNS，得到边缘入口地址；第二步是与 443 建立 TCP；第三步客户端发送 ClientHello，其中携带 SNI。第四步，frps 在握手完成前读取 SNI，从自己的 HTTPS 路由表中找到匹配 proxy；第五步，它把已经包含 ClientHello 的完整连接交给对应 frpc 工作连接；第六步，frpc 把字节送到 `localIP:localPort`；第七步，后端 HTTPS 服务完成 TLS 握手并接收 HTTP。这个顺序说明一个常见误解：frps 不能在读取 SNI 后再把“已丢弃 ClientHello”的剩余流量发给后端，因为后端仍需要完整 ClientHello 才能完成同一次握手。源码的共享连接设计正是为了保留已预读字节。

路由冲突发生在第二张表，而不是在 DNS。两个 frpc 同时登记同一个 `customDomains` 时，路由器不知道该把同一 SNI 交给谁，应当报冲突或拒绝后一个登记，而不应只依赖请求偶然落到某个节点。部署多台 frps 时，也要确保 DNS、负载均衡和每台入口上的 proxy 可达状态符合预期；在某台入口没有对应工作连接时，客户端只连接到这一台的地址并不会“自动借用另一台入口”的登记关系。

SNI 和证书 SAN 又不是互相证明。攻击者可以在 ClientHello 中声称任意可打印名称，因而路由器不能把“这个名称能选中一条工作连接”理解为“声称者拥有名称”。真正让客户端抵抗冒充的是证书链、有效期、密钥用途以及名称验证。自签证书实验只是本机教学捷径；生产应由受控 CA 签发短期证书，客户端只信任明确的 CA，并在证书轮换后验证旧会话和新握手的不同表现。

### 证书链、路由与 HTTP 名称的排障顺序

排障最好按协议发生顺序，而不是按“浏览器提示”来猜。先用 DNS 命令确认名称到哪个入口；再用 `openssl s_client -connect 入口:443 -servername 业务名 -showcerts` 确认 SNI 抵达以及服务器返回链；最后用 `curl --resolve` 把名称和地址拆开。若 SNI 不对，第二步可能直接被关闭；若 SNI 路由正确但证书未知，第二步能看到后端证书，却无法完成信任验证；若验证通过而应用返回 404/421，通常要进入 HTTP Host、路径和应用虚拟主机层。

证书文件需要包含服务端可证明身份的证书链。通常 leaf 证书放第一张，随后是签发它的 intermediate，根证书由客户端信任库单独持有。不要把私钥放进 `fullchain.pem`，也不要为了消除链错误把 `-k` 或关闭验证作为生产修复。自签实验中，leaf 同时被当作根信任锚，这只用于本地单机观察；它不代表真实分层 PKI。

名称覆盖还要考虑通配符规则。证书的 `*.example.test` 只代表一个标签层级，不能按普通 shell 通配符想象它会覆盖任意深度；IP 地址名称则应在 subjectAltName 中使用 IP 类型，而不是只把点分十进制写成 DNS 类型。`customDomains` 是 FRP 的精确路由配置，不会替你扩展证书通配能力。

### TLS 透传的边界

FRP HTTPS 虚拟主机只读取 ClientHello 就可以分流，因此不需要为 `app.example.test` 保存私钥。应用看到的是经隧道送达的 TLS 字节，frps 并未解密应用 HTTP。它能看到 SNI、网络元数据和流量大小，不能天然看到路径、Bearer token 或业务正文。若改用 `https2https`/`https2http` 客户端插件，语义已经从“边缘只选路”变成“frpc 参与 TLS/HTTP”，需分别规划证书、私钥、Host 重写和证书热更新。

安全上，SNI 本身通常是明文的 ClientHello 扩展，也不是访问授权。相同 SNI 的路由登记冲突仍由 frps 拒绝；SNI 匹配也不能取代应用认证或下一篇的客户端证书身份。

## 动手实验

实验只模拟 FRP 看到 ClientHello 后透传给本地服务的关键环节，不修改系统 hosts。准备 OpenSSL 3.x 和 curl：

{% raw %}
```bash
set -eu
LAB="$HOME/edge-tunnels-03-lab"
mkdir -p "$LAB"
cd "$LAB"
openssl req -x509 -newkey rsa:2048 -nodes -days 2 \
  -keyout leaf.key -out fullchain.pem \
  -subj "/CN=app.example.test" \
  -addext "subjectAltName=DNS:app.example.test"
openssl s_server -accept 127.0.0.1:9443 \
  -cert fullchain.pem -key leaf.key -www >server.log 2>&1 &
SERVER_PID=$!
trap 'kill "$SERVER_PID" 2>/dev/null || true' EXIT
sleep 1
```
{% endraw %}

先让 URL 名、SNI 和 SAN 都匹配，`--resolve` 只替换 DNS 地址，不替换 TLS 名称：

{% raw %}
```bash
curl --noproxy '*' --silent --show-error --resolve app.example.test:9443:127.0.0.1 \
  --cacert fullchain.pem https://app.example.test:9443/
openssl s_client -connect 127.0.0.1:9443 \
  -servername app.example.test -CAfile fullchain.pem -verify_return_error \
  -brief </dev/null 2>&1 | grep -E 'Verification|Protocol version'
```
{% endraw %}

**预期输出：** curl 输出 OpenSSL 测试页，含 `s_server -www`；第二条输出包含 `Verification: OK` 和某个 TLS 版本。随后只改 SNI，证书和监听端口不动：

```bash
openssl s_client -connect 127.0.0.1:9443 \
  -servername wrong.example.test -CAfile fullchain.pem \
  -verify_hostname wrong.example.test -verify_return_error -brief </dev/null
```

**预期：** 失败并出现 `hostname mismatch`。这证明 TCP 可达不代表名称可信。再令 URL/SNI 为 `app.example.test`、HTTP Host 另设：

```bash
curl --noproxy '*' --silent --show-error \
  --resolve app.example.test:9443:127.0.0.1 \
  --cacert fullchain.pem https://app.example.test:9443/ \
  -H 'Host: internal.example.test' | head -n 20
```

测试页仍会成功；FRP 真正用于选路的仍是握手阶段 SNI，而服务在解密后看到的是第二个 Host。清理进程和实验目录：

```bash
kill "$SERVER_PID"
wait "$SERVER_PID" 2>/dev/null || true
trap - EXIT
cd "$HOME"
rm -rf "$LAB"
```

## 常见误区与排障

| 现象 | 更可能的层 | 处理 |
|---|---|---|
| `no server name indicated` 或 443 无路由 | SNI 未到达/为空，或 `customDomains` 未匹配 | 用 `openssl s_client -servername ...`；逐字核对 DNS 名和 proxy 路由名 |
| SNI 路由成功后报 `certificate signed by unknown authority` | 证书链/信任锚 | 在客户端加入正确 root/intermediate；检查服务端是否发送完整 chain |
| `certificate is not valid for ...` | URL 主机与 SAN 不一致 | 重签覆盖业务名称的证书，不要关闭名称验证 |
| HTTP 返回错误虚拟主机 | TLS 已解密但 Host/authority 不符应用配置 | 抓应用日志，单独核对 Host；不要改 `customDomains` 来碰运气 |
| frpc 登录报 x509 名称错误 | frpc→frps 传输 TLS 的 `serverName`/frps SAN | 修正 `transport.tls.serverName`，它不是公网业务域 |

## 自测题

<details markdown="1">
<summary>1. 为什么 frps 不需要业务证书私钥也能分发 HTTPS？</summary>

答案：它只读取 ClientHello 的 SNI 选择工作连接，后续 TLS 字节透传；私钥和 HTTP 解密留在应用端。
</details>
<details markdown="1">
<summary>2. `customDomains`、SAN 和 SNI 三者谁决定路由？</summary>

答案：SNI 是请求携带的值，`customDomains` 是 frps 的登记规则；两者匹配后选路。SAN 只在客户端验证服务端证书时使用。
</details>
<details markdown="1">
<summary>3. 业务域证书与 frpc 的 `serverName` 能否共用一个配置值？</summary>

答案：通常不能。前者证明业务 HTTPS 服务，后者验证 frpc 到 frps 的传输端证书，验证的对象、握手和证书可以完全不同。
</details>
<details markdown="1">
<summary>4. SNI 与 HTTP Host 不一致一定失败吗？</summary>

答案：不一定。若应用接受该 Host，TLS 仍可成功；但这可能造成路由与应用虚拟主机、审计语义不一致，应明确控制。
</details>

## 延伸阅读与参考资料

- [FRP Client Configuration（v0.72.1 当前文档）](https://gofrp.org/en/docs/reference/client-configures/)
- [FRP v0.72.1 release](https://github.com/fatedier/frp/releases/tag/v0.72.1)
- [v0.61.0 `frpc_full_example.toml`](https://github.com/fatedier/frp/blob/v0.61.0/conf/frpc_full_example.toml)
- [v0.61.0 HTTPS SNI 读取源码](https://github.com/fatedier/frp/blob/v0.61.0/pkg/util/vhost/https.go)
- [v0.61.0 HTTPS proxy 路由源码](https://github.com/fatedier/frp/blob/v0.61.0/server/proxy/https.go)
- [RFC 6066：TLS Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066#section-3)
- [`openssl-s_server` 手册](https://docs.openssl.org/3.0/man1/openssl-s_server/)

## 下一篇预告

下一篇把“传输加密”推进到 frps 传输层 mTLS：既验证服务器，也让 frps 验证客户端证书，并进一步说明证书链验证、FRP 身份、`NewProxy` 路由授权和应用层认证为何仍是不同层。
