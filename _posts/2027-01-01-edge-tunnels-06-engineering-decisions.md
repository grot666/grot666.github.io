---
layout: post
title: "隧道与零信任连接 · 第6篇：工程决策框架"
date: 2027-01-01
author: yucheng YAN
tags: ["edge-tunnels", "architecture", "NAT", "TLS", "operations"]
series: "edge-tunnels"
series_title: "隧道与零信任连接——FRP、SNI、TLS 与边缘接入"
series_order: 6
description: "以信任边界、路由身份、故障域和凭据轮换决定 FRP、VPN、反向代理与 HTTPS 透传，不用组件名代替需求。"
---

## 学习目标

- 先判断是否真的需要 NAT 穿透，再判断 TCP、HTTPS 终止或 TLS 透传。
- 用连接方向、身份、路由、规模、运维和 blast radius 比较 FRP、VPN 与反向代理。
- 给出路由身份、token/证书轮换、多跳信任和安全灰度的验收项。
- 区分连接健康、入口健康、控制面健康与工作负载健康。
- 形成可执行的决策树、实验清单和回滚门槛。

## 前置知识

默认已读前五篇。架构基线为 **FRP v0.61.2**；写作时对固定 tag **v0.72.1** 做了最新版本对照。本文只称固定源码/配置所证明的能力，不宣称未来兼容。WireGuard 和 NGINX 的比较停留在其官方概述：WireGuard 提供端到端 peer 的加密网络接口和可选 persistent keepalive；NGINX reverse proxy 转发请求，frp 则由 NAT 内客户端主动连接服务器、注册代理。具体企业产品、托管 VPN 和云负载均衡能力需另外验证。

## 引子

### 先问五个问题，不要从“穿透工具”选型

1. **入站需求是否不可消除**：若边缘只需向云端拉取任务，出站 Web/API 队列往往比额外监听端口更小。
2. **谁主动发起连接**：NAT 后 FRP client 可主动控制；VPN peer 依赖路由和 UDP 状态；反向代理通常要求上游本身可由代理到达。
3. **路由对象是什么**：单端口 TCP、HTTP host/path、全 IP 网段、还是应用身份？路由粒度决定最小权限和可观测标签。
4. **TLS 终止在哪里**：末端应用保留私钥时用 TCP/HTTPS 透传；入口审计或统一 WAF 需要终止，但终止者进入明文信任域。
5. **谁能承担故障和凭据泄露**：一个 token 能注册多少端口、一个 CA 能签发多少客户端、故障后影响多少站点。

## 正文

### 选择矩阵

| 维度 | FRP v0.61.2 | VPN（以 WireGuard 高层模型） | 反向代理（以 NGINX 高层模型） |
|---|---|---|---|
| 解决重点 | NAT 后端主动注册公开端口/域名 | 对等端形成受信网络接口，再依赖 IP 路由 | 入口代客户连接已可达的上游 |
| 最小连接方向 | client 主动连 frps | peer 建立/维持加密隧道，通常需 NAT keepalive | client→proxy→upstream |
| 路由身份 | proxy name、remote port、域名/路径；用户前缀可参与 | peer public key + Allowed IP | Host/path/upstream 地址 |
| TLS 策略 | TCP 透传，或 HTTP/HTTPS 配置；控制通道另有 TLS | 隧道层加密；应用 TLS 仍应单独决策 | 常在边界终止 TLS，也可透传 TCP，但终止位置改变可见性 |
| 优势 | 单端口映射与较轻客户端；适合明确出口 | 多主机、任意内部服务、L3/L4 策略更自然 | HTTP 可治理、缓存、统一入口、路径可观测 |
| 代价/限制 | v1 运行时路由在单 frps 进程，需处理单点和容量 | 地址规划、Allowed IP、密钥、路由和分片安全性 | upstream 不可达时需另做隧道/VPN；终止 TLS 扩大信任域 |
| 适合先验证 | 少量确定服务、只开放特定端口 | 管理边缘网段、多个服务或节点管理 | 已有私网连接，主要是 HTTP/API 暴露 |

矩阵不是打分表。若需求是“中心访问 NAT 后某一 TCP 端口”，FRP 候选可最小；若需求是“几百个边缘主机互联”，FRP 大量端口与凭据将比 VPN 路由更难审计；若上游已经能从代理到达，先用反向代理，不应为了表现“穿透能力”再套 FRP。

```mermaid
flowchart TD
  A[边缘只需主动出站吗] -->|是| A1[优先队列/API拉取；不暴露监听]
  A -->|否| B{中心能否直接或经现有VPN到达上游}
  B -->|是| C{主要是HTTP路径治理吗}
  C -->|是| D[反向代理；明确TLS终止和上游健康]
  C -->|否| E[VPN或现有私网防火墙策略]
  B -->|否| F{只需少量固定端口吗}
  F -->|是| G[验证FRP；限制路由和凭据]
  F -->|否| H[验证VPN网段方案与边缘分片]
  G --> I{必须维护端到端TLS私钥吗}
  I -->|是| J[TCP/HTTPS透传；验证SNI与CA]
  I -->|否| K[可控入口终止；记录解密边界]
```

### NAT 需求、TCP 与 HTTPS 透传

FRP 的价值来自 client 位于 NAT 后主动注册；若双方都有稳定私网出口，增加 frps 只会多一个凭据、进程和端口占用面。先证明“为什么不能仅出站”与“谁需要主动入站”。测试时分别记录 DNS 地址、源/目的 IP、端口、代理是否执行 CONNECT、TLS Server Name 和最终服务证书。

TCP 代理只承载字节，应用 TLS 私钥可保留在边缘；HTTPS 透传也让 frps 依据 SNI/域名路由，但必须仍验证末端证书、SNI 和协议版本。终止 TLS 的反向代理能插入 WAF、请求日志和统一身份，却获得明文；若入口被入侵，泄露面不同于只转发密文。业务选择应写入安全边界图，不把“443”当加密策略。

### route identity 是权限，不只是人类可读名称

`proxy name`、remote port、host/path 是可操作的路由身份，user 前缀能影响最终 name，但名称不能代替认证。身份设计应满足四件事：稳定且唯一、能映射审计对象、能独立吊销、不能因重试重复创建路由。避免所有站点共用 token 并各自声明高权限端口；按环境、站点组或设备类切分认证范围，frps 的 allowPorts、allow 域名和访问控制仍需与代理配置交叉验证。

mTLS 增强“连接来自持有某私钥的客户端”的证明，但不自动限制该客户端可注册哪些路由。token/客户端证书和 route authorization 必须分层。客户端将 token 写进环境变量或受限文件，禁止进入命令行、日志和配置镜像；证书私钥权限至少应为仅运行用户可读。审计日志至少含 client、proxy、remote address、连接结果、重连次数和配置版本，却不能记录 secret。

### 凭据与证书轮换

安全轮换不是“换文件后重启”。用双阶段兼容窗口：

1. 新旧凭据同时被认证端信任，单个小范围客户端切新凭据。
2. 通过入口探测、连接日志和指标验证后扩大。
3. 每轮保留独立回滚窗口；只有所有客户端进入新凭据，才撤销旧凭据。
4. 验证旧凭据确实失败，并记录撤销时间、影响实例和回滚方式。

FRP v0.61.2 的 `auth.token` 是运行配置；TLS 客户端/服务端证书可分别通过 `transport.tls.certFile`、`keyFile`、`trustedCaFile` 组织，但每次具体更新需要兼容旧 CA/新 CA 的过渡证书链。多跳场景中，企业代理、frps、边缘应用可能有三组不同 CA：轮换一跳时不得顺便替换其他跳的 trust store。服务端证书轮换还要确认 `serverName` 和时钟；mTLS 客户端轮换要验证业务身份而非仅文件存在。

### 规模、HA、blast radius 与健康语义

v0.61.2 frps 在进程内创建 control、proxy、visitor 和 vhost manager；因此传统负载均衡后的多个副本不是透明共享路由表。HA 必须先回答“断开后 client 能否确定回到正确 server，旧 server 的端口与新 server 如何交接”。若不能，宁可明确单实例 SLO 和预热回连，也不要把副本数写成可用性承诺。

blast radius 可用 `受影响站点 × 可注册路由 × 可访问依赖` 估算。共享 token、泛化端口和高权限边缘账号的乘积应被拆开。横向扩展先按站点组/信任域分片 frps，而不是只加副本；每片仍需限额、配额、日志和恢复演练。容量门槛应包含 client/proxy/connection p95、重连密度、开放文件、CPU、内存、流量和端口拒绝率。

“连接活着”只回答第一层：FRP control heartbeat 不能证明本地服务、数据库、证书或业务事务。推荐指标链：`入口探测成功率 → frps client/proxy/connection → frpc 重连与 healthCheck → workload readiness → 业务关键事务`。其中一个失败时不要用“隧道连接 Healthy”吞掉下游失败；业务 SLO 也不要让短暂隧道抖动误报为应用缺陷。

## 动手实验

在独立目录取得固定 v0.61.2 二进制，准备一个本地 18080 服务、frps 7000 和 frpc TCP 路由 19000。以下故障注入专门证明连接层与工作负载层：

```bash
set -eu
LAB=$HOME/edge-tunnels-lab06
mkdir -p "$LAB" && cd "$LAB"
curl -fsSLO https://github.com/fatedier/frp/releases/download/v0.61.2/frp_0.61.2_linux_amd64.tar.gz
tar -xzf frp_0.61.2_linux_amd64.tar.gz
FRP=$PWD/frp_0.61.2_linux_amd64
cat > frps.toml <<'EOF'
bindAddr = "127.0.0.1"
bindPort = 7000
auth.method = "token"
auth.token = "lab-only"
allowPorts = [{ start = 19000, end = 19010 }]
EOF
cat > frpc.toml <<'EOF'
serverAddr = "127.0.0.1"
serverPort = 7000
auth.method = "token"
auth.token = "lab-only"
loginFailExit = false
[[proxies]]
name = "web-01"
type = "tcp"
localIP = "127.0.0.1"
localPort = 18080
remotePort = 19000
EOF
"$FRP/frps" -c frps.toml >frps.log 2>&1 & SPID=$!
python3 -m http.server 18080 --bind 127.0.0.1 >backend.log 2>&1 & BPID=$!
"$FRP/frpc" -c frpc.toml >frpc.log 2>&1 & CPID=$!; sleep 2
printf 'local='; curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18080/
printf 'tunnel='; curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:19000/
kill "$CPID"; wait "$CPID" 2>/dev/null || true
printf 'after-frpc-local='; curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18080/
printf 'after-frpc-tunnel='; curl --max-time 2 -sS -o /dev/null -w '%{http_code}\n' \
  http://127.0.0.1:19000/ || echo 'unreachable as expected'
```

预期输出：

```text
local=200
tunnel=200
after-frpc-local=200
after-frpc-tunnel=unreachable as expected
```

该反证只证明“工作负载仍存在、隧道身份已消失”；它不证明 frps 故障，也不证明重连恢复。再做 token 轮换实验：只改 frps token，保留旧 frpc，重启 frps；日志应出现认证失败。随后将 frpc 改为新 token、重启并恢复 200。最后撤销旧 token、确认旧配置无法登录。若用 mTLS，重复同一双阶段步骤替换 CA/客户端证书，并额外检查证书链与 SNI。

清理：

```bash
kill "$SPID" "$BPID" 2>/dev/null || true
wait 2>/dev/null || true
cd "$HOME" && rm -rf "$LAB"
```

## 常见误区与排障

### 故障排查表

| 现象 | 判断顺序 | 决策 |
|---|---|---|
| 远端失败、边缘本地 200 | 先查 frpc、route、frps listener | 连接/认证故障，不重启工作负载 |
| 连接正常、应用 5xx | workload readiness、下游依赖、事务日志 | 隧道无罪，按应用 SLO 排查 |
| 第二个 client 注册同一路由失败 | proxy name、remote port、user、旧注册清理 | 修 route identity，不换成随机端口掩盖冲突 |
| 轮换时大量重连 | 兼容窗口、认证端、客户端版本 | 暂停扩散，回退上一批凭据并缩小并发 |
| 代理/VPN 都可通 | 暴露面、管理成本、故障域、TLS 终止 | 选择满足最小信任的单路径，删除重复长期通道 |
| frps 副本扩容后访问随机失败 | 控制连接所在实例、路由内存、负载分配 | 不宣称 HA；实施分片/会话归属或单实例恢复模型 |

### 实验室验收清单与安全上线

- **需求门**：记录出站替代方案、必须入站端口、数据分级、RTO/RPO 与升级负责人。
- **路由门**：每个 proxy/peer/upstream 有唯一 owner，端口白名单，名称冲突和旧路由清理可测试。
- **信任门**：DNS、SNI、CA、mTLS、企业 proxy bypass 和时钟分别验收；测试错误证书必须失败。
- **故障门**：注入 frps、frpc、业务、DNS、代理各自失败，指标能区分，不让一个绿色状态覆盖全链路。
- **容量门**：峰值连接与 traffic 的 1.5–2 倍阶梯压测，观察 p95/p99、FD、goroutine、丢包和重连密度。
- **轮换门**：新旧凭据重叠，小比例滚动，旧凭据拒绝可证明；演练完整回滚。
- **灰度门**：先 1 个非生产站点、再 5%、25%、全部；每阶段至少一个完整观察窗口，无错误放大时才继续。
- **退出门**：保存配置审计、凭据吊销、端口关闭、DNS/防火墙移除和备份恢复；删除实验 VM/容器与临时 CA。

安全 rollout 不在同一变更同时切换架构、版本、CA、代理和路由。canary 只使用最小权限路由；失败时先停止扩散并保留证据，再撤销新凭据、回滚可逆配置，最后清理监听端口。没有可逆删除路径和可观测门槛的“临时隧道”不是实验，而是长期生产债务。

## 自测题

<details markdown="1">
<summary>为什么“边缘 NAT”是 FRP 候选必要条件，却不是充分条件？</summary>

答案：补充唯一出站方案和连接需求。
</details>

<details markdown="1">
<summary>TCP 透传与反向代理终止 TLS 谁能看到明文？</summary>

答案：分别说明私钥和 blast radius。
</details>

<details markdown="1">
<summary>同名 proxy、token 和证书三者各自解决什么身份问题？</summary>

答案：为什么不能互相替代。
</details>

<details markdown="1">
<summary>两个 frps 副本为何不等于共享路由表的 HA？</summary>

答案：写出控制连接归属与恢复步骤。
</details>

<details markdown="1">
<summary>入口探测绿色但数据库事务失败，如何证明问题不在 FRP？</summary>

答案：给出本地、入口与业务事务三组证据。
</details>

## 延伸阅读与参考资料

- [FRP v0.61.2 README](https://github.com/fatedier/frp/tree/v0.61.2)
- [v0.61.2 frpc 完整配置](https://github.com/fatedier/frp/blob/v0.61.2/conf/frpc_full_example.toml)
- [v0.61.2 frps 完整配置](https://github.com/fatedier/frp/blob/v0.61.2/conf/frps_full_example.toml)
- [v0.61.2 server/service.go](https://github.com/fatedier/frp/blob/v0.61.2/server/service.go)
- [v0.61.2 client/connector.go](https://github.com/fatedier/frp/blob/v0.61.2/client/connector.go)
- [固定比较点 v0.72.1 frpc 配置](https://github.com/fatedier/frp/blob/v0.72.1/conf/frpc_full_example.toml)
- [WireGuard 官方 Quick Start](https://www.wireguard.com/quickstart/)
- [NGINX 官方 Reverse Proxy 指南](https://docs.f5.com/nginx/admin-guide/web-server/reverse-proxy/)

## 下一篇预告

系列正文到此结束。接下来的工程工作不是继续堆组件，而是把本文的矩阵变成组织模板：每项隧道登记 owner、路由、凭据、信任链、健康定义、容量基线、回滚人和下次轮换日期。
