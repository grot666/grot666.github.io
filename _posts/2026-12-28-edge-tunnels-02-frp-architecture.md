---
layout: post
title: "隧道与零信任连接 · 第2篇：frpc/frps 架构与精确配置"
date: 2026-12-28
author: yucheng YAN
tags: ["edge-tunnels", "FRP", "reverse tunnel", "TCP", "HTTPS"]
series: "edge-tunnels"
series_title: "隧道与零信任连接——FRP、SNI、TLS 与边缘接入"
series_order: 2
description: "拆开 frpc/frps 的控制连接、工作连接与代理表，给出固定 v0.61.2 的 TCP 和 HTTPS TOML，并在本机 Docker 验证。"
---

## 学习目标

读完并完成实验后，你将能够：

- 画出 frpc、frps、监听端口、内部服务和访问者之间的控制面与数据面。
- 解释一次外部 TCP 连接为什么可能依赖登录连接、代理注册和随后建立的工作连接。
- 使用固定 v0.61.2 的 TOML 写出 TCP 代理和 HTTPS/SNI 代理。
- 区分 frp token/OIDC、TLS、上游服务认证、dashboard 和 server plugin 的职责边界。
- 在纯本地 Docker 网络验证：`remotePort` 回程与 `customDomains` 回程分别按何种键选中代理。

## 前置知识

请先理解上一篇的“出站不是入站”、端口映射、TLS 终止和 TLS 透传。本文的二进制基线是 **frp v0.61.2**；版本化事实只来自固定 tag 源码和实际打开的当前官方文档。实验需要 WSL、bash、curl 和 Docker。示例中只使用本机回环地址、Docker DNS 和 `example.test`，不包含真实域名、凭据或内部拓扑。

## 引子

FRP 常被画成一条从公网到内网的单向线，但这条简图隐藏了两个关键步骤：内网的 `frpc` 先向 `frps` 建立控制关系并登记代理；外部访问到达后，服务器才需要把这次连接与客户端侧服务关联起来。删除 `frpc` 进程，不只是断掉某一个数据流，也会让服务器失去继续承载该客户端代理表的会话。

因此，“7000 端口通了吗”只能回答控制端口是否可连接；“外部 6000 端口通了吗”回答的是某条 TCP 代理入口；“SNI 为 demo.example.test 能否访问”则回答 HTTPS 虚拟主机路由。三者不是同一个测试。

## 正文

### 1. 控制连接登记能力，工作连接承载一次访问

`frpc` 启动后，用 `serverAddr/serverPort` 找到 `frps`，完成配置所选的认证，并通过控制连接登记代理。服务端保留一张逻辑代理表：代理名、类型、监听键以及发送到哪个客户端。对 TCP 类型，监听键主要是 `remotePort`；对 HTTPS 类型，服务端的共享入口是 `vhostHTTPSPort`，具体选择还要看 TLS ClientHello 的 SNI 是否匹配已登记的 `customDomains`。

当外部访问者连接已登记的监听器，`frps` 将该次连接与对应 `frpc` 关联。`frpc` 创建或取得到内部服务的连接，并在两侧交付字节。FRP 使用控制消息协调连接和状态；真正的用户数据不应该被理解成“仍写在登录消息里”。v0.61.2 还支持 TCP 多路复用、连接池等传输选项，所以**逻辑上的控制通道与数据通道，不等于永远一一对应两个物理 TCP 会话**。

排障时可按三次“选择”定位：第一次，`frpc` 选择哪个 `frps` 地址和认证材料；第二次，`frps` 按代理类型选择监听端口或虚拟主机规则，并确认该客户端可登记；第三次，`frpc` 使用代理配置里的内部地址连接服务。只观察第一步成功、第二步有日志，不能代替第三步真正收到应用响应。日志若只显示连接建立，仍应从访问者侧分别验证 TCP、TLS、HTTP，避免把不同层的失败全部写成“隧道不通”。

```mermaid
flowchart LR
  U[外部访问者] -->|用户连接| L[frps 代理监听器]
  C[frpc] -->|先发起控制连接：认证 + 注册代理表| S[frps 控制面]
  S -.->|登记/选择 proxy| L
  L -->|请求或取得工作连接| C
  C -->|连接 localIP:localPort| O[内部服务]
```

这张图也界定了信任：

- `frpc → frps` 的控制端点需要认证和传输保护。
- `frps` 是代理监听、代理选择和部分传输配置的权威。
- `frpc` 能访问哪些本地地址，决定代理最终能抵达多大的内部面。
- 访问者到 `frps` 的可达，并不等于访问者已通过上游应用身份认证。

### 2. v0.61.2 的服务端与 TCP 配置

以下服务端片段使用固定 v0.61.2 完整示例确认过的字段：

```toml
bindAddr = "127.0.0.1"
bindPort = 7000
auth.method = "token"
auth.token = "lab-only-token"
```

客户端配置使用点号键和 `[[proxies]]` 数组；不要把 v0.61.2 的 TOML 写成旧的 INI 段：

```toml
serverAddr = "frps"
serverPort = 7000
auth.method = "token"
auth.token = "lab-only-token"

[[proxies]]
name = "lab-http"
type = "tcp"
localIP = "origin"
localPort = 80
remotePort = 6000
```

`auth.method` 在 v0.61.2 默认就是 token，本文仍显式写出，方便把客户端和服务端配置并排审查。`localIP` 可以是客户端容器能解析或路由的地址；配置里的 `origin` 会由 `frpc` 的网络栈解析，不是由 `frps` 解析。`remotePort` 则由 `frps` 监听，且服务器必须有权限绑定，宿主机或上层负载均衡器还要允许对应入站。

### 3. HTTPS 代理：共享端口，SNI 选表

服务端需要为虚拟主机增加 HTTPS 监听：

```toml
bindAddr = "0.0.0.0"
bindPort = 7000
vhostHTTPSPort = 8443
auth.method = "token"
auth.token = "lab-only-token"
```

客户端代理的精确 v0.61.2 形状是：

```toml
[[proxies]]
name = "lab-https"
type = "https"
localIP = "origin-tls"
localPort = 443
customDomains = ["demo.example.test"]
```

HTTPS 类型用于按主机名路由 TLS 流量。访问者连接 `frps:8443` 并在 ClientHello 中带 SNI `demo.example.test` 时，服务端用该名称命中上表，再把连接送到 `origin-tls:443`；业务 TLS 证书仍由内部服务提供。实验使用 `curl --resolve`，只是把域名映射到回环地址，不会改变 curl 发送的 SNI。

不要把这个 HTTPS 代理和 FRP 的客户端 `https2http` 插件混为一谈。普通 `https` 代理的职责是路由 TLS；`https2http` 插件则在客户端侧终止 HTTPS，再连接一个本地 HTTP 地址。后者需要证书和私钥，也把明文边界移动到了运行 `frpc` 的位置。

### 4. auth、dashboard、plugin 各管一层

v0.61.2 官方完整示例支持 `auth.method = "token"` 或 OIDC；本文实验只用 token，因为它最容易离线复现。token 必须是客户端与服务端同一份共享秘密，泄露后能够让攻击者尝试登记代理；它不等于访问者的应用令牌，也不自动保护从 `frps` 到内部服务的上游协议。

服务端 dashboard 是另一组监听能力。v0.61.2 的完整示例使用：

```toml
webServer.addr = "127.0.0.1"
webServer.port = 7500
webServer.user = "admin"
webServer.password = "replace-before-use"
```

`webServer.addr = "127.0.0.1"` 的意义不只是“方便”，而是避免把管理面默认暴露给所有网络。若远程访问 dashboard，应在 FRP 外部增加访问控制和受保护传输，不应简单改成 `0.0.0.0`。

server plugin 同样不是业务数据转换器。v0.61.2 可为 `httpPlugins` 配置 `Login`、`NewProxy` 等操作，由外部 HTTP 处理器参与服务端判定。它可以缩小“所有持 token 者都能注册任意端口”的边界，但调用链、失败闭合、插件可用性和插件自身认证也都要单独设计。FRP 既不能替代插件的授权策略，也不会因 HTTPS 上游证书有效而自动信任一个插件响应。

因此最小权限设计至少分别回答：谁能连接控制端口，谁能创建代理，哪些端口或域名允许登记，哪个本地服务可被访问，以及访问者是否还需上游身份。把这些问题压缩成“一个 token 保护全部”，会让凭据泄露、路由错误和应用授权缺失共同落在同一个失败域。插件回调失败时应预先决定拒绝还是可用性优先，不能在故障现场才临时猜测。

### 5. v0.61.2 与当前最新线的已验证差异

2026-12-18 实际打开官方“身份认证”文档时，当前最新发布线为 **v0.72.1**；与本文 v0.61.2 基线相比，以下差异是文档明确写出的：

| 能力 | v0.61.2 基线 | 当前官方文档 |
|---|---|---|
| 共享 token | 支持 `auth.token`；本文实验语法 | 仍作为基础方式 |
| token 从文件读取 | 固定 v0.61.2 示例未提供 `tokenSource` | 文档标记 v0.64.0 新增；tokenSource 与 token 互斥 |
| 外部命令取得 token | 固定 v0.61.2 示例未提供 | 文档标记 v0.66.0 新增，且需显式 `--allow-unsafe=TokenSourceExec` |
| `https2http` 证书热刷新 | 不把该能力写进本基线 | 文档标记 v0.72.0 可在 reload 后重新读取续期证书 |
| 本文 TCP/HTTPS 结构 | `[[proxies]]`、`type`、`localIP`、`localPort`、`remotePort/customDomains` | 当前参考文档仍呈现相同核心结构 |

因此不能把 `tokenSource` 直接抄进 v0.61.2，也不能从当前页面反推旧版支持某项热刷新。固定配置回滚到旧版时，应以 tag 内配置结构体和完整示例为准。

## 动手实验

下面下载固定 v0.61.2 二进制，准备一个普通 nginx、一个带自签证书的 nginx，再启动 `frps` 与 `frpc`。所有监听只发布到 WSL/Docker 宿主机的回环地址。

```bash
set -euo pipefail
LAB="$HOME/edge-tunnels-frp-lab"
mkdir -p "$LAB"
curl -fsSL \
  https://github.com/fatedier/frp/releases/download/v0.61.2/frp_0.61.2_linux_amd64.tar.gz \
  -o "$LAB/frp.tar.gz"
tar -C "$LAB" -xzf "$LAB/frp.tar.gz" --strip-components=1

docker network create edge-frp-lab

docker run --rm -v "$LAB:/work" alpine:3.21 sh -ceu '
  apk add --no-cache openssl >/dev/null
  openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
    -subj "/CN=demo.example.test" \
    -keyout /work/server.key -out /work/server.crt >/dev/null 2>&1
'

cat > "$LAB/nginx-tls.conf" <<'EOF'
events {}
http {
  server {
    listen 443 ssl;
    ssl_certificate /etc/nginx/server.crt;
    ssl_certificate_key /etc/nginx/server.key;
    location / { return 200 "tls-origin\n"; }
  }
}
EOF

docker run -d --name frp-origin --network edge-frp-lab nginx:alpine
docker run -d --name frp-origin-tls --network edge-frp-lab \
  -v "$LAB/nginx-tls.conf:/etc/nginx/nginx.conf:ro" \
  -v "$LAB/server.crt:/etc/nginx/server.crt:ro" \
  -v "$LAB/server.key:/etc/nginx/server.key:ro" nginx:alpine

cat > "$LAB/frps.toml" <<'EOF'
bindAddr = "0.0.0.0"
bindPort = 7000
vhostHTTPSPort = 8443
auth.method = "token"
auth.token = "lab-only-token"
EOF

cat > "$LAB/frpc.toml" <<'EOF'
serverAddr = "frps"
serverPort = 7000
auth.method = "token"
auth.token = "lab-only-token"

[[proxies]]
name = "lab-http"
type = "tcp"
localIP = "frp-origin"
localPort = 80
remotePort = 6000

[[proxies]]
name = "lab-https"
type = "https"
localIP = "frp-origin-tls"
localPort = 443
customDomains = ["demo.example.test"]
EOF

docker run -d --name frps --network edge-frp-lab \
  -p 127.0.0.1:6000:6000 -p 127.0.0.1:8443:8443 \
  -v "$LAB:/opt/frp:ro" alpine:3.21 \
  /opt/frp/frps -c /opt/frp/frps.toml
sleep 2
docker run -d --name frpc --network edge-frp-lab \
  -v "$LAB:/opt/frp:ro" alpine:3.21 \
  /opt/frp/frpc -c /opt/frp/frpc.toml
sleep 3

curl --noproxy '*' -fsS http://127.0.0.1:6000/ | grep -q "Welcome to nginx"
curl --noproxy '*' -kfsS --resolve demo.example.test:8443:127.0.0.1 \
  https://demo.example.test:8443/ | grep -q "tls-origin"
docker logs frpc 2>&1 | grep -E 'lab-http|lab-https'
```

**预期结果**：6000 返回 nginx 欢迎页，8443 使用 SNI 命中 `lab-https` 后返回 `tls-origin`；`frpc` 日志出现两条代理启动信息。TCP 例子由 `remotePort` 选择，HTTPS 例子由 `vhostHTTPSPort` 上的 SNI 选择。若 TCP 成功而 HTTPS 失败，优先检查 SNI 名称、`customDomains`、证书服务是否监听 443，以及是否误用代理环境；不要先改 token。

清理时删除容器、网络和整个专用实验目录：

```bash
# cleanup
docker rm -f frpc frps frp-origin frp-origin-tls
docker network rm edge-frp-lab
rm -rf "$HOME/edge-tunnels-frp-lab"
```

## 常见误区与排障

- **只测 7000**：控制端口成功只证明握手与认证路径，不能证明某个代理已登记或数据监听器已发布。
- **frps 返回端口不可用时只改防火墙**：先检查同一 `remotePort` 是否被占用、`allowPorts` 是否限制，以及 `docker -p` 是否只发布了回环地址。
- **HTTPS 用 IP 访问却期望按域名路由**：证书名称和 SNI 是独立输入；`--resolve` 保留域名，而直接访问 IP 通常发送 IP 目标或无预期 SNI。
- **把 token 当零信任全集**：共享秘密只能回答“frpc 是否被接纳”，不能自动授权访问者、限制业务 API，也不能证明内部服务是正确证书主体。
- **dashboard 向公网开放就能运维**：dashboard 是管理面，server plugin 是策略扩展点；两者都可能扩大攻击面和可用性依赖。

## 自测题

<details markdown="1">
<summary>自测 1：同一个 frpc 可以同时登记多种代理吗？</summary>
可以；配置中的每个 <code>[[proxies]]</code> 是一项代理，名称应唯一，类型和监听/路由字段必须与该类型匹配。
</details>

<details markdown="1">
<summary>自测 2：为什么 HTTPS 流量不只看 remotePort？</summary>
HTTPS 虚拟主机共享服务端 vhostHTTPSPort，并使用 SNI/customDomains 选择代理；remotePort 是 TCP 代理的典型监听键。
</details>

<details markdown="1">
<summary>自测 3：控制连接已登录但代理失败，优先看哪里？</summary>
看代理注册错误、端口占用、allowPorts、frpc 到 localIP/localPort 的路由和后端监听；控制认证成功不证明这些条件都满足。
</details>

<details markdown="1">
<summary>自测 4：把 tokenSource 写进 v0.61.2 合理吗？</summary>
不合理。当前官方文档明确标记 tokenSource 从 v0.64.0 起增加；v0.61.2 的精确配置应继续使用已验证的 auth.token。
</details>

## 延伸阅读与参考资料

- [frp 当前官方中文文档：TCP & UDP 代理](https://gofrp.org/zh-cn/docs/features/tcp-udp/)（已实际打开）
- [frp 当前官方中文文档：身份认证](https://gofrp.org/zh-cn/docs/features/common/authentication/)（已实际打开，其中标注 tokenSource 的版本）
- [frp 当前官方中文文档：为本地 HTTP 服务启用 HTTPS](https://gofrp.org/zh-cn/docs/examples/https2http/)（已实际打开，用于区分插件与普通 HTTPS 透传）
- [frp v0.61.2 固定 tag：frpc_full_example.toml](https://github.com/fatedier/frp/blob/v0.61.2/conf/frpc_full_example.toml)
- [frp v0.61.2 固定 tag：frps_full_example.toml](https://github.com/fatedier/frp/blob/v0.61.2/conf/frps_full_example.toml)
- [frp v0.61.2 固定 tag：代理配置结构](https://github.com/fatedier/frp/blob/v0.61.2/pkg/config/v1/proxy.go)
- [frp v0.61.2 固定 tag：服务端插件协议](https://github.com/fatedier/frp/blob/v0.61.2/doc/server_plugin.md)

## 下一篇预告

下一篇将继续做协议面的选择：比较 FRP HTTPS、TCP 上承载 TLS、SNI 路由与 mTLS，建立证书、服务器名和访问身份分层验证清单。
