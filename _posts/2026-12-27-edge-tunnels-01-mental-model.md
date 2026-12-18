---
layout: post
title: "隧道与零信任连接 · 第1篇：从 NAT 到 TLS 的网络心智模型"
date: 2026-12-27
author: yucheng YAN
tags: ["edge-tunnels", "FRP", "NAT", "TLS", "SNI"]
series: "edge-tunnels"
series_title: "隧道与零信任连接——FRP、SNI、TLS 与边缘接入"
series_order: 1
description: "先画清出站、入站、端口转发和 TLS 信任边界，再判断应使用 TCP 隧道还是 HTTPS/SNI 路由。"
---

## 学习目标

读完并完成实验后，你将能够：

- 区分地址转换、出站连接和可被外部发起的入站连接，不再把“能上网”理解成“能被访问”。
- 为 TCP 透传与 HTTPS/SNI 虚拟主机选择正确的路由依据。
- 画出 TLS 终止与 TLS 透传中，证书、明文和信任边界分别落在哪里。
- 检查一条端口转发的源端、目的端、监听地址和授权边界，而不只看端口号是否开放。
- 用本地 Docker 证明：同一内部网络可直达，不等于宿主机已经拥有入站入口。

## 前置知识

你需要知道 IPv4 地址、TCP 连接、端口、HTTP Host 头和 TLS 客户端握手的基本含义，不需要事先使用 FRP。本文使用“边缘主机”泛指位于网络边界、能够接收连接的节点，使用“内部服务”泛指不直接暴露公网端口的通用服务；两者不代表任何特定项目、机房或业务拓扑。

本系列实现基线固定为 **frp v0.61.2**。2026-12-18 实际打开的当前官方文档对应的最新发布线为 v0.72.1，但本文只建立协议层心智模型，不借用未验证版本的行为。文中涉及的端口监听、TCP/HTTPS 代理概念，均与当前官方《TCP & UDP》文档所描述的基本模型一致。

## 引子

一台机器能下载软件包，不能推出“它允许从互联网直接访问”的结论。下载过程通常先由机器发起一个出站 TCP 连接；响应只是沿已有连接返回。外部访问内部服务则反过来：外部客户端要主动发起新连接，经过路由、地址转换、防火墙或隧道，最终找到内部进程。前者是“自己出去”，后者是“别人进来”。

隧道并不改变这条判断，只是改变连接的建立方向和中继方式。FRP 客户端通常主动连向服务器，服务器再用已经登记的代理规则，把之后到达某个监听点的连接送回客户端侧。真正值得画的不是一条漂亮的箭头，而是：谁可以建立连接、谁持有明文、谁验证身份、谁决定路由。

## 正文

### 1. NAT 解决映射，不自动创造入站权限

多数网络都让内部地址共用少量外部地址。地址转换设备记录“内部套接字 → 外部套接字”的会话；内部主机先发起连接，设备才知道响应该往哪里送。由于映射通常与连接状态绑定，它不是永久的“欢迎任何外部连接”。

```mermaid
flowchart LR
  I[内部主机 10.0.0.8] -->|出站 TCP，源地址被转换| N[NAT / 防火墙]
  N --> P[公网目的端]
  P -->|已有连接的响应| N
  N --> I
```

主动入站需要独立的允许路径：公网路由、防火墙放行、NAT 端口映射、负载均衡器监听，或反向隧道均可能提供这条路径。只说“端口 8443 映射到了 10.0.0.8:443”还不够，应同时记录公网监听地址、允许的来源范围、协议、内部目的端以及这条规则删除后的行为。

端口转发是字节流的“接力”，不是身份认证。一个可以任意打开本地端口的转发工具，相当于把内部服务新增到更大的可达范围。应把“网络可达”与“应用已授权”分开检查：先确认连接能到达，再确认应用或 TLS 身份允许该连接者。

还要区分“机器侧端口”和“请求者看到的端口”。内部服务可以只监听 `127.0.0.1:8080`，转发进程却运行在同一网络命名空间并能够连接它；如果服务只绑定旧的 IPv4 地址，转发器用 IPv6 或容器 DNS 发起连接就仍会失败。监听地址决定进程接受谁，发布端口决定宿主机把谁接进来，防火墙决定网络层是否放行，应用认证则决定连接建立后能否继续。四层中任何一层看似正常，都不能自动替代另外三层的证据。

### 2. TCP 隧道按端口，HTTPS 隧道还可按 SNI

TCP 代理的基本模型是：边缘监听一个固定端口，连接到达后把流量关联到内部服务端口。官方 TCP 示例正是 `remotePort` 对 `localIP/localPort` 的映射。它不需要理解 SSH、数据库或 HTTPS 的业务语法，因此适合任意字节流；代价是一个 TCP 监听端口通常只能对应一个可辨识的服务入口。

HTTPS 则通常复用同一个公网 443 端口。TLS ClientHello 的 Server Name Indication（SNI）可在加密握手建立前携带目标主机名，边缘组件据此选择后端连接，TLS 数据随后仍可由后端终止。这是“主机名路由”，不是读取 HTTP 路径或请求体；它也不能替代证书校验。

```mermaid
flowchart LR
  C1[客户端访问 a.example.test] -->|TLS ClientHello: SNI=a| E[公网 443]
  C2[客户端访问 b.example.test] -->|TLS ClientHello: SNI=b| E
  E -->|a 的连接| A[内部 TLS 服务 A]
  E -->|b 的连接| B[内部 TLS 服务 B]
```

如果上游协议不发送 SNI，例如部分原始 TCP 客户端，那么无法依靠这个特征在同一 443 上区分服务。若需要路径级路由、请求重写或统一 WAF，通常必须在边缘终止 TLS，先得到 HTTP 明文；若要求边缘不持有业务明文，则更适合透传。

### 3. TLS 终止和 TLS 透传改变的不是“是否加密”

**TLS 终止**意味着边缘拥有服务证书私钥，完成服务端 TLS。边缘检查明文 HTTP 后，可能再以新的 TLS 连接访问内部服务。此时从客户端到边缘、从边缘到内部是两段独立 TLS；证书、会话密钥和信任策略也可以不同。边缘能做路径路由，却同时成为明文与私钥的信任边界。

**TLS 透传**意味着边缘只根据 SNI 或其他握手前信息选择目标，不解密应用数据，服务证书私钥保留在内部。客户端验证的仍是内部服务证书；边缘只能影响连接是否送达，不能把已加密的数据读成 HTTP。

```mermaid
flowchart TD
  subgraph T[终止]
    C1[客户端] -->|TLS 1| E1[边缘：持有证书并解密]
    E1 -->|可为 TLS 2 或明文| O1[内部应用]
  end
  subgraph P[透传]
    C2[客户端] -->|同一条 TLS| E2[边缘：路由连接]
    E2 -->|密文原样转发| O2[内部应用：持有证书]
  end
```

“HTTPS 隧道”不应被当成自动身份授权。TLS 证明连接到的是证书允许的名称，但未必证明访问者是谁；客户端证书（mTLS）、应用会话、OIDC 或其他授权仍需另外配置。反过来，FRP 自身认证只解决 frpc 是否可向 frps 登记代理，也不能替代上游 HTTPS 的服务器证书校验。

### 4. 一张连接审查表比一张拓扑图更有用

新增任何入口前，至少写下六项：

| 问题 | 需要确定的内容 |
|---|---|
| 谁发起 | 外部用户主动入站，还是内部进程主动出站 |
| 谁监听 | 宿主机、FRP 服务器、容器端口、代理或应用 |
| 用什么路由 | 目的端口、SNI、HTTP Host、HTTP path |
| TLS 在哪里结束 | 一次还是两次握手；哪一端持有私钥 |
| 谁认证谁 | frp 隧道认证、TLS 服务器认证、客户端身份与应用授权各自是谁 |
| 失败时怎样收回 | 删除监听、端口映射、域名和授权，不让旧入口残留 |

## 动手实验

实验只创建本机 Docker 网络，不访问任何真实边缘。先准备三个容器：内部服务 `origin` 不发布端口，侦察容器与它同网；另一个入口容器把 18080 映射到自身 80。

```bash
set -euo pipefail
LAB_NET=edge-model-lab

docker network create "$LAB_NET"
docker run -d --name edge-origin --network "$LAB_NET" nginx:alpine
docker run --rm --network "$LAB_NET" curlimages/curl:8.17.0 \
  sh -c 'curl -fsS http://edge-origin/ | grep -q "Welcome to nginx"'

docker run -d --name edge-ingress --network "$LAB_NET" \
  -p 127.0.0.1:18080:80 nginx:alpine
curl -fsS http://127.0.0.1:18080/ | grep -q "Welcome to nginx"

# 只看显式发布项，不把容器私网 IP 当作公网入口
if docker port edge-origin 80/tcp | grep -q .; then
  echo "unexpected: origin has a published port" >&2
  exit 1
else
  echo "origin: no host port published"
fi
docker port edge-ingress 80/tcp
```

**预期结果**：同网 `curlimages/curl` 能访问 `edge-origin`；`edge-origin` 的端口表为空；`edge-ingress` 仅把宿主机回环地址 `127.0.0.1:18080` 发布到容器 80。`--network` 先建立内部可达性，`-p` 才建立宿主机侧入口。若宿主机仍无法通过 18080 访问，应检查端口占用和 Docker 的 WSL 代理，而不是修改 `origin` 的容器名。

```bash
# cleanup
docker rm -f edge-origin edge-ingress
docker network rm edge-model-lab
```

## 常见误区与排障

- **“机器能访问公网，所以公网也能访问机器”**：方向、连接状态和入站放行不是同一件事。
- **“开放 443 就能处理所有 HTTPS”**：没有 SNI、证书名称或域名路由，443 只是一个 TCP 端口。
- **“FRP 加 token 后上游服务就安全了”**：token 只参与隧道两端认证；应用身份、授权和审计仍在服务侧。
- **“TLS 透传时代理完全看不到内容”**：应用数据仍是密文，但代理通常仍可观察目的地址、时序、流量大小；SNI 也可能可见。
- **只查容器内部连通性**：优先从真正的客户端侧按四段检查：DNS/名称、TCP、TLS、HTTP。

## 自测题

<details markdown="1">
<summary>自测 1：同一网段为何不代表公网可达？</summary>
因为同网段路由只解决相邻节点之间的可达；公网发起的连接还必须经过外部路由、NAT/负载均衡、防火墙和监听端点。
</details>

<details markdown="1">
<summary>自测 2：为什么 TCP 代理通常按端口，而 HTTPS 可复用 443？</summary>
TCP 代理可以不理解业务；HTTPS 的 TLS ClientHello 提供 SNI，使路由器可在不解密应用数据时按主机名选目标。
</details>

<details markdown="1">
<summary>自测 3：TLS 透传是否消除隧道认证？</summary>
不会。透传解决业务 TLS 放置位置；FRP 客户端与服务器仍需按其支持的方式认证，内部应用仍要授权访问者。
</details>

<details markdown="1">
<summary>自测 4：一次端口转发扩大了哪些信任边界？</summary>
至少扩大网络可达范围，并可能使转发端点、服务器进程和监听机器加入流量可影响的边界；若把监听绑定到所有地址，来源范围还会进一步扩大。
</details>

## 延伸阅读与参考资料

- [frp 当前官方中文文档：安装与启动](https://gofrp.org/zh-cn/docs/setup/)（已实际打开）
- [frp 当前官方中文文档：TCP & UDP 代理模型](https://gofrp.org/zh-cn/docs/features/tcp-udp/)（已实际打开）
- [frp v0.61.2 固定 tag：客户端完整配置示例](https://github.com/fatedier/frp/blob/v0.61.2/conf/frpc_full_example.toml)
- [frp v0.61.2 固定 tag：服务端完整配置示例](https://github.com/fatedier/frp/blob/v0.61.2/conf/frps_full_example.toml)

## 下一篇预告

下一篇将进入 frpc/frps：分清控制连接、工作连接和代理数据路径，列出 v0.61.2 的精确 TCP/HTTPS TOML 写法，并在一个纯本机 Docker 网络里验证代理表和回程。
