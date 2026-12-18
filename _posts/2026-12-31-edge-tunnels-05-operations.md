---
layout: post
title: "隧道与零信任连接 · 第5篇：运行、重连与可观测性"
date: 2026-12-31
author: yucheng YAN
tags: ["edge-tunnels", "FRP", "reconnect", "observability", "proxy"]
series: "edge-tunnels"
series_title: "隧道与零信任连接——FRP、SNI、TLS 与边缘接入"
series_order: 5
description: "以 FRP v0.61.2 为可复验基线，拆解重连、单实例路由表、keepalive、健康检查、企业代理与容量观测。"
---

## 学习目标

- 说清 frpc 控制连接断开后的登录、退避和路由重建顺序。
- 区分 FRP 控制面健康、端到端连接健康和本地工作负载健康。
- 用日志、进程、端口与 Prometheus 指标识别重连风暴。
- 验证 `transport.proxyURL` 的 HTTP CONNECT 出站路径，以及 TLS 拦截、DNS 和 CA 的冲突边界。
- 用同一套 WSL 实验记录 frpc 重连前后代理端口、路由和指标的变化。

## 前置知识

需要 Linux 基础命令、TCP/TLS 基本概念及 WSL。本文固定 **frp v0.61.2**（v0.61 线最后一个 tag）；实验只允许二进制、配置和源码版本相符。写作时另外打开了当时最新发布 **v0.72.1** 的固定 tag，仅做差异比较，不把新字段用于 v0.61.2。尤其是新版独立 `metricsServer`、`transport.tls.useSystemCa` 不能反向抄进 v0.61.2。所有数字只在“已验证”语境成立，不等于一台服务器的产品化容量承诺。

## 引子

### 断线不是单次网络错误，而是状态机

frpc 先登录 frps，取得控制通道，再发送代理注册。源码在首次登录使用 `loopLoginUntilSuccess`；默认 `loginFailExit = true` 时，第一次失败会结束服务，外部进程管理器才决定重启。设为 `false` 才让 frpc 持续登录。控制连接建立后再次关闭，`keepControllerWorking` 会进入另一层循环：一分钟窗口内前三次快速重试为 200ms，之后以 1 秒、2 倍因子退避并带 10% 抖动，最大 20 秒；每次具体登录还用指数退避。这个“失败登录循环 + 控制通道循环”解释了日志为何可能出现成组重试，而不是固定每秒一条。

重连成功只代表新控制连接和代理注册成功，不代表所有既有业务连接自动存活。TCP 长连接在中间状态可能需要应用自行重试；new connection 才会从服务端的当前路由走到客户端本地端口。应用层要实现有限重试、幂等语义和明确超时，不能让 TCP 断线变成数据库事务重复提交。

大规模同时断网时，内置抖动只把单个客户端分散 10%，不足以替代发布策略。应分批恢复客户端，限制进程管理器额外重启，监控每分钟登录次数、失败率和控制连接数；再逐段放宽并发。避免在 systemd 或容器重启策略之外再叠一个一秒循环，否则“frpc 退出→管理器重启→登录失败”会绕过自身退避。每个批次应先等待心跳稳定和入口探测成功，再进入下一批；对同一配置、同一故障域的设备，必须保留足够观察窗口，避免只看进程存活就加速恢复。超过预设错误率时立即停止扩散，并记录当前批次与已恢复比例。

## 正文

### 路由表属于一个 frps 进程

v0.61.2 的 `Service` 初始化内存中的 `ControlManager`、`proxy.Manager`、vhost router、插件和 visitor manager。代理端口、域名和活跃控制对象因此是该进程的运行时路由，而不是跨实例共享数据库。第二个 frps 不能仅靠相同配置或同一负载均衡器自动获得第一台的路由。即使把两个实例都放在 VIP 后，frpc 必须落在同一个拥有其控制注册的实例；普通四层负载均衡不能理解 FRP 控制会话，故简单“复制 Pod 数”不是共享路由表的 HA。

单实例容量不是一个可从代码配置中直接背书的连接上限。需同时测量：监听端口数、活跃 client/proxy 数、每秒新连接、并发 work connection、入出流量、文件描述符、goroutine、CPU、内存、内核连接队列和远端服务延迟。`transport.maxPoolCount = 5` 限制每个代理连接池上限，不是全局服务器容量；代理类型、`tcpMux`、应用长短连接与 TLS 都会改变成本。上线前应按预期峰值的 1.5–2 倍做阶梯压测，观察 p95/p99 与拒绝连接，而不能把一次成功 curl 当容量结论。

### keepalive、心跳和工作负载探针不是一回事

| 层次 | v0.61.2 表达 | 能证明什么 | 不能证明什么 |
|---|---|---|---|
| TCP keepalive | `transport.tcpKeepalive`；client/server 连接间探测间隔 | 内核 TCP 路径是否能存活 | 业务是否返回正确结果 |
| FRP control heartbeat | 默认 client 发送间隔 10 秒、server timeout 90 秒；负值可禁用 | 控制连接是否近期有 FRP 心跳 | 本地 HTTP/数据库是否可用 |
| 代理 health check | `healthCheck.type=tcp/http`，http 要求 2xx | frpc 到本地服务的探针结果 | 远端全链路、下游依赖是否健康 |
| workload readiness | 应用自己的 `/readyz`/数据库探针 | 依赖是否具备服务资格 | FRP 路由是否注册或经过认证 |

因此控制连接正常、`frp_server_client_counts` 为 1，仍可能因为本地服务退出而请求失败。反过来，本地服务健康也不能证明 frpc 能到达 frps。生产告警至少串联三层：入口探测、FRP client/proxy/connection 指标、工作负载 readiness。

### 企业 HTTP 代理：先验证 CONNECT，再验证 TLS

v0.61.2 的唯一传输代理配置是 `transport.proxyURL`，仅用于 `protocol = "tcp"`；源码先解析代理，再让底层 dial 连接代理，之后建立 FRP TLS。典型值是 `http://proxy.example:8080`。不要猜测 `plugin` 下的代理字段，也不要把 `HTTPS_PROXY` 理解为任意协议自动兜底。DNS 解析位置取决于代理类型和 URL；需要核对企业代理是否代理远端 DNS、是否允许目标域名/端口、是否返回 CONNECT 200。

TLS interception 是另一个信任边界。企业代理若只做 HTTP CONNECT 隧道，FRP 端点 TLS 可以端到端到 frps；若代理中途签发证书，frpc 的证书信任或 `transport.tls.serverName` 会失败。开启 frpc 的 `certFile/keyFile` 并在 frps 配置可信 CA 是 mTLS；拦截代理拿不到合法客户端私钥，不应通过“把 CA 塞进系统”掩盖。若公司要求拦截，必须由安全治理确认是否允许独立 TLS 旁路；否则只对明确的 FRP 主机做代理 bypass，不做全局 `NO_PROXY=*`。同时检查 `/etc/resolv.conf`、企业 DNS、`openssl s_client -connect host:port -servername host` 和 `-CAfile` 返回的证书链。

### 从指标到容量与风暴判断

v0.61.2 开启 `enablePrometheus` 后，FRP 服务端 `/metrics` 提供当前 client、proxy、connection gauge 和流量 counter；它们回答“当前注册了什么、流过多少”，不替代操作系统和业务指标。采集时必须固定指标名、label 和统计窗口，例如把一分钟内 `login to server success` 次数与 client gauge 的净变化并列。大量重登录但 client 数稳定，通常意味着链路抖动；client 与 proxy 同时归零且恢复缓慢，更可能是 frps 重启、证书或网络段问题。connection_counts 降到零只说明当时没有工作连接，不能直接判定路由离线。

重连风暴的判据最好同时包含三个阈值：一分钟登录尝试数超过平时基线若干倍、同一时段失败比例持续升高、恢复时间随客户端规模超线性增长。只设平均连接数告警会漏掉“短时间内所有客户端抖动一次”的热点。观察 p50/p95 登录时延和“最后成功注册”时间，逐批放开恢复；达到错误预算一半时停止扩散，保留旧实例证据并回滚网络或凭据变更。不要以重启 frpc 作为默认缓解，因为它会抹掉退避状态，进一步同步重试。

容量实验也要保留负对照。先以 1 个 client、1 个 proxy 和固定请求率建立基线，再按 10、25、50 个客户端阶梯增长，每档维持至少三个心跳周期。记录每秒新连接、并发连接、客户端/代理数、流量、CPU、RSS、文件描述符和 p99 业务时延；再制造单个站点掉线，确认其他路由不受影响。只有这些指标同时通过，才可把结果写成该硬件、内核、FRP 配置和网络条件下的容量区间。跨机器或更换 TLS、pool、代理后必须重测，不能复用一个数字。

## 动手实验

```bash
set -eu
LAB=$HOME/edge-tunnels-lab05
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
webServer.addr = "127.0.0.1"
webServer.port = 7500
webServer.user = "admin"
webServer.password = "lab-only"
enablePrometheus = true
EOF
cat > frpc.toml <<'EOF'
serverAddr = "127.0.0.1"
serverPort = 7000
auth.method = "token"
auth.token = "lab-only"
loginFailExit = false
transport.tls.enable = true
transport.proxyURL = "http://127.0.0.1:3128"
[[proxies]]
name = "web-01"
type = "tcp"
localIP = "127.0.0.1"
localPort = 18080
remotePort = 19000
healthCheck.type = "http"
healthCheck.path = "/"
healthCheck.intervalSeconds = 2
healthCheck.maxFailed = 2
EOF
cat > connect-proxy.py <<'PY'
import select, socket, socketserver
class Proxy(socketserver.StreamRequestHandler):
    def handle(self):
        line = self.rfile.readline().decode().strip()
        method, authority, _ = line.split()
        while self.rfile.readline() not in (b"\r\n", b"\n", b""):
            pass
        if method != "CONNECT":
            self.wfile.write(b"HTTP/1.1 405 Method Not Allowed\r\n\r\n"); return
        host, port = authority.rsplit(":", 1)
        upstream = socket.create_connection((host, int(port)))
        print(line, flush=True)
        self.wfile.write(b"HTTP/1.1 200 Connection Established\r\n\r\n")
        self.wfile.flush()
        sockets = [self.connection, upstream]
        while True:
            ready, _, _ = select.select(sockets, [], [], 60)
            if not ready: break
            for source in ready:
                data = source.recv(65536)
                if not data: return
                (upstream if source is self.connection else self.connection).sendall(data)
class Server(socketserver.ThreadingTCPServer):
    allow_reuse_address = True
Server(("127.0.0.1", 3128), Proxy).serve_forever()
PY
"$FRP/frps" -c frps.toml >frps.log 2>&1 & SPID=$!
python3 connect-proxy.py >proxy.log 2>&1 & PPID=$!
python3 -m http.server 18080 --bind 127.0.0.1 >backend.log 2>&1 & BPID=$!
"$FRP/frpc" -c frpc.toml >frpc.log 2>&1 & CPID=$!
sleep 2
curl -fsS http://127.0.0.1:19000/ | head -1
curl -fsS -u admin:lab-only http://127.0.0.1:7500/metrics |
  grep -E 'frp_server_(client_counts|proxy_counts|connection_counts)'
grep '^CONNECT 127.0.0.1:7000' proxy.log
kill "$SPID"; sleep 2; grep 'try to connect to server\|connect to server error' frpc.log | tail -4
"$FRP/frps" -c frps.toml >>frps.log 2>&1 & SPID=$!; sleep 5
curl -fsS http://127.0.0.1:19000/ | head -1
```

典型节选（时间、目录名因机器而异）：

```text
<!DOCTYPE HTML>
frp_server_client_counts 1
frp_server_proxy_counts{type="tcp"} 1
frp_server_connection_counts{name="web-01",type="tcp"} 0
CONNECT 127.0.0.1:7000 HTTP/1.1
try to connect to server...
connect to server error: dial tcp 127.0.0.1:7000: connect: connection refused
login to server success
```

上述代理只是记录 CONNECT 的实验器，不具备生产代理的认证、审计和 ACL。不要把生产凭据写进 URL；真实环境由公司代理返回 CONNECT 200 后，frps 仍看到加密 FRP TLS，而非明文业务。按如下命令撤销实验资源：

```bash
kill "$CPID" "$SPID" "$BPID" "$PPID" 2>/dev/null || true
wait 2>/dev/null || true
cd "$HOME" && rm -rf "$LAB"
```

## 常见误区与排障

### 故障排查表

| 现象 | 先查 | 可行处理 |
|---|---|---|
| frpc 启动即退出 | `loginFailExit`、token、版本和认证日志 | 默认确认权限；允许持续重连时显式设 false，并配置进程策略 |
| control 反复断开 | server heartbeat、NAT/防火墙、frps 负载、TLS 时钟 | 看重连间隔与证书链；分批恢复，不调高单点并发 |
| 代理计数为 0 | health check 和本地端口 | 停业务探针导致代理删除时，先修本地依赖，再观察恢复 |
| 经过代理登录失败 | CONNECT 状态、代理允许端口、DNS | 验证 URL、目标端口和 bypass；不要把 SOCKS/HTTPS 字段乱换 |
| TLS 证书错误 | SNI、证书链、CA、时钟、拦截代理 | 对目标做旁路或合规建立受信任链；不关闭验证 |
| frps 重启后短时端口不可用 | 内存路由重建日志、frpc 连接、端口占用 | 路由恢复后再探测业务；验证客户端批量回连预算 |

## 自测题

<details markdown="1">
<summary>为什么 `client_counts=1` 不能证明某应用请求成功？</summary>

答案：应分别指出控制连接、本地探针和应用事务。
</details>

<details markdown="1">
<summary>`loginFailExit=false` 改变首次登录还是控制连接退避？</summary>

答案：给出两类循环的作用。
</details>

<details markdown="1">
<summary>`maxPoolCount=5` 是否是 frps 总连接上限？</summary>

答案：说明为何不是。
</details>

<details markdown="1">
<summary>HTTP 代理返回 CONNECT 200 后，还可能在哪一层失败？</summary>

答案：列出 CA、SNI、客户端证书和 frps 强制 TLS。
</details>

<details markdown="1">
<summary>两个 frps 前置同一负载均衡器为何不自动共享路由表？</summary>

答案：给出控制连接与内存注册的理由。
</details>

## 延伸阅读与参考资料

- [FRP v0.61.2 README](https://github.com/fatedier/frp/tree/v0.61.2)
- [v0.61.2 frpc 完整配置](https://github.com/fatedier/frp/blob/v0.61.2/conf/frpc_full_example.toml)
- [v0.61.2 frps 完整配置](https://github.com/fatedier/frp/blob/v0.61.2/conf/frps_full_example.toml)
- [v0.61.2 client/service.go：登录循环与快速退避](https://github.com/fatedier/frp/blob/v0.61.2/client/service.go)
- [v0.61.2 client/connector.go：代理拨号与 TLS 顺序](https://github.com/fatedier/frp/blob/v0.61.2/client/connector.go)
- [v0.61.2 client/health/health.go：TCP/HTTP 探针语义](https://github.com/fatedier/frp/blob/v0.61.2/client/health/health.go)
- [v0.61.2 server/service.go：单实例运行时管理器](https://github.com/fatedier/frp/blob/v0.61.2/server/service.go)
- [固定比较点 v0.72.1 frps 配置](https://github.com/fatedier/frp/blob/v0.72.1/conf/frps_full_example.toml)

## 下一篇预告

下一篇不从产品名出发，而从“谁需要主动入站、谁拥有凭据、谁承受故障域”建立决策树，比较 FRP、VPN 与反向代理，并给出凭据轮换、双跳信任和安全灰度方案。
