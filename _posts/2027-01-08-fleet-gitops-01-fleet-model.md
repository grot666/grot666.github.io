---
layout: post
title: "Fleet 规模的 GitOps——边缘集群与控制面工程 · 第1篇：Fleet 抽象与目标态模型"
date: 2027-01-08
author: yucheng YAN
tags: ["fleet-gitops", "GitOps", "Argo CD", "Kubernetes", "edge"]
series: "fleet-gitops"
series_title: "Fleet 规模的 GitOps——边缘集群与控制面工程"
series_order: 1
description: "把多个 Kubernetes 集群建模为具有库存、策略、目标态、信任区与故障域的 fleet，而不是把 cluster Secret 成比例复制。"
---

## 学习目标

完成本文后，你应能：

- 用五个字段唯一描述一个成员：身份、目的地、所有者、目标态来源和可接受新鲜度。
- 区分 **inventory、policy、target state、observed state**；给每层指定一个权威系统，避免两个面同时写。
- 为每个集群标注信任区、故障域和连通模式，并计算一次变更可能影响的成员数与比例。
- 写出平台团队与应用团队的权限边界，令“谁能改什么、在哪里改、多久可见”可审计。
- 在 WSL 中生成 fleet 清单，验证库存基数、重复目的地、策略缺项和状态过期；目标是 0 个结构错误。

## 前置知识

需要理解 Kubernetes 声明式对象、Argo CD Application/ApplicationSet、Secret 与 RBAC。本文的控制面实现基线是 **Argo CD v3.5.x**，目标集群实验范围是 **Kubernetes 1.36/1.37**。这里固定 v3.5.0 的行为和源码，不把后续 v3.5 补丁、Agent 0.x 或其他主分支上的变化当作承诺。

Argo CD 官方架构仍把 application-controller 定义为持续比较 desired 与 live、发现 OutOfSync 并可采取纠正动作的组件；repo-server 负责生成 manifests。[Argo CD v3.5 architecture](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/architecture/)。cluster Secret 则是中央侧保存目标地址和连接参数的声明；[固定 v3.5.0 `util/db/cluster.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/db/cluster.go) 可用于核对其读取过程。

## 引子

十个集群时，手工维护十条 Application 看似容易；一百个集群时，真正难的是回答：哪一条配置有权影响谁，哪个状态是最新的，断网后绿色图标还剩多少可信度。若只把 fleet 理解成“Application 数量”，就会把库存、策略、部署内容和健康观测压进同一对象，任何一个字段都无法单独审计。

本文使用以下定义：

- **inventory**：成员身份和静态属性，不表示部署动作；
- **policy**：哪些成员、团队或应用允许做什么，属于约束；
- **desired state**：Git 中承诺要达到的配置；
- **target state**：某时刻将 policy 展开到某成员后得到的可部署集合；
- **observed/live state**：从目标 API 观察到的当前对象；
- **status freshness**：观察结果相对本地时间的可接受滞后。

## 正文

### 1. 先建立 fleet 的稳定抽象

最小的可审计库存建议包含：

```yaml
clusterId: edge-017
purpose: production
ownerTeam: platform-edge
apiEndpointRef: secret/argocd/edge-017
trustZone: workload-restricted
failureDomain: zone-c-01
connectivity: intermittent-outbound
desiredRevision: refs/tags/site-2027.01.0
maxStatusAgeSeconds: 300
```

`clusterId` 是跨控制面稳定身份；域名、证书、IP 与 Secret 名可以轮换。`apiEndpointRef` 指向可执行连接定义，不应把 token 写入库存。`desiredRevision` 可固定提交或受保护 tag，基线实验不要使用移动的 `HEAD`。

库存变化与应用变化分属不同评审。删除 inventory 应明确意味着“停止纳管、保留目标，还是主动清理”。升级平台组件也不能通过修改 `purpose` 或 `trustZone` 偷换授权。每个字段都要有 schema、负责人和变更来源；free-form CSV 只能用于实验，生产库存应被校验与访问控制。

### 2. policy 把目标态压缩成可证明的选择

把“生产环境必须装组件 A”和“成员 edge-017 应装组件 A”分开。前者是 policy，后者是 target state 的一次展开结果。一个成员同时命中生产策略、区域策略和团队豁免时，必须定义优先级；“最后应用者获胜”不是可复现规则。

```text
inventory(cluster) + policy(revision R) + overlay(team/site)
        -> target state(cluster, R)
```

target state 必须可再生成，因此保存至少 policy revision、inventory revision、渲染器版本和输出摘要。用 Argo CD ApplicationSet 生成 Application 时，这层输入位于 generator；template 是展开模板，application-controller 才执行 diff/sync。[ApplicationSet v3.5 guide](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/application-set/) 对这条边界有明确描述。

基数与 blast radius 要在展开前检查。例如变更可能命中 80 个 production 成员，就应先验证 1 个金丝雀、再一批 5 个，最后扩大。generator 不应因为一个空列表或一次失败请求自动解释为“删除全部”。

### 3. trust zone 与 failure domain 不是同一种划分

**trust zone** 依据身份与权限：谁能读取凭据、谁能修改配置、谁接受谁的请求。**failure domain** 依据故障是否相关：区域、控制面 shard、Git 服务、网络出口、镜像仓库、证书颁发链。一个区域可能包含多个信任区；一个证书 CA 也可能跨越多个区域成为共同故障域。

因此至少维护两棵标签树，而不是一列 `environment=prod`：

| 维度 | 例子 | 风险问题 |
|---|---|---|
| trust zone | 平台控制、团队工作负载、受限设备 | 中央凭据可写多少成员？ |
| failure domain | site、出口、CA、Git、control-plane shard | 一次中断最多影响多少成员？ |
| connectivity | persistent inbound、intermittent outbound、disconnected | 谁建立连接？离线多久可接受？ |

“边缘”不是安全结论。一个成员长期出站联网，也不等于控制面能入站访问其 API；反之，定时批量传输也不等于在线 reconcile。

### 4. connected 与 disconnected 的状态契约

connected 成员可以持续上报；disconnected 成员只能在连接恢复后补齐。平台必须为两者分别规定：

1. 本地是否可使用已缓存的 desired state；
2. Git、镜像和凭据是否也可在离线时获得；
3. 中央显示 `stale` 的阈值；
4. 恢复后是事件补发、全量校验还是重建快照；
5. 冲突时谁的配置有权胜出。

`status` 不是 target state 的复制。中央看到的 Application status 即使正确，也可能是上一次连接留下的观察。每次状态至少记录 `observedAt`、`sourceRevision`、成员 ID 和观测路径；freshness 用墙上时钟和中心收集时间分别判断，不能只看颜色。

### 5. 平台与应用团队的责任分界

平台团队负责 fleet schema、cluster identity、准入策略、证书和 Secret 轮换、故障域、容量、回滚与全局状态新鲜度。应用团队负责应用 desired manifests、AppProject 内允许的 repo/destination/resource kind、应用健康条件与发布窗口。

平台可以把成员选择权委托给 team，但不应让应用仓库直接编辑目标集群凭据或全局 policy。Argo CD 的 cluster Secret 同时是连接描述和高价值凭据边界；最小 RBAC、namespace 和资源限制必须在赋予 Application 写权限前生效。责任表还应规定应急路径：平台是否能暂停自动同步，应用团队能否回滚自己的 revision，任何一方都不能用关闭 freshness 告警替代恢复。

### 6. 把一次 fleet 变更写成可核验账本

仅有目标清单还不能证明变更可控。每次审批应留下输入、展开、执行和观察四份证据。输入账本记录 inventory/policy 的 revision 与审批人；展开账本记录命中的成员 ID、应用名和渲染摘要；执行账本记录分批顺序、开始与结束时间；观察账本记录每批的状态、同步结果、失败成员及最终是否继续。账本不是取代 Git 的第二份配置权威，而是帮助回答“某个目标为何进入本次发布”。

例如一个站点标签从 `wave-2` 改为 `wave-1`，表面上只改 inventory，一次展开却可能让应用提前进入发布；若仅审批 Application YAML，原因根本不可见。反过来，一个 policy 的通用白名单增加一种 ClusterRole，也可能在多个 AppProject 上扩大风险。分别保存两类输入的 revision，使审批者可以比较 `inventory-before/after` 和 `policy-before/after`，而不是从最终生成物反推变更原因。

目标态与观测态必须能用同一个成员键 join。只使用目标 API URL，会让 DNS 别名、地址迁移和证书轮换破坏历史关联；只使用 Secret 名，又会与对象生命周期耦合。稳定 `clusterId` 放在 inventory、Application label、状态事件与审计记录中，连接地址则作为可轮换属性。若一个成员更换控制系统，可先冻结旧 ID，再建立新 ID 做迁移，不应在同一 ID 上同时保存两套 desired 来源。

分批规则也应形成数据，而不是值班人员口头判断。每批至少包括成员数量、允许共同故障域、失败率停止条件、最长观察窗口和回滚对象。首批不要把同一区域、同一 Git 出口或同一凭据签发链的成员全部覆盖。这样即使单个问题不属于应用本身，也能通过故障域边界及时停止。

最后要测试“无动作”的正确性。空 generator 输出可能是合法的“该策略确实删除全部成员”，也可能是仓库权限、API 分页或模板错误；两者必须有不同信号。平台应为来源读取失败、来源读取成功但集合为空、成员被策略排除设置三类状态，并要求删除超过阈值时人工确认。真正的 fleet 工程不只验证期望资源最终出现，也要验证错误输入不会被悄悄解释为合法的全量删除。

## 动手实验

实验只模拟 fleet 决策，不触发部署。保存同一个脚本两次，第二次把两个成员故意写成同一 `clusterId`，观察校验失败。

```bash
mkdir -p fleet-lab && cd fleet-lab
python3 - <<'PY'
import json, time
rows = [
 {"clusterId":"edge-017","trustZone":"workload-restricted","failureDomain":"zone-c-01","ownerTeam":"platform-edge","connectivity":"intermittent-outbound","desiredRevision":"site-2027.01.0","maxStatusAgeSeconds":300,"observedAt":int(time.time())},
 {"clusterId":"edge-023","trustZone":"team-b","failureDomain":"zone-c-02","ownerTeam":"team-b","connectivity":"connected","desiredRevision":"site-2027.01.0","maxStatusAgeSeconds":120,"observedAt":int(time.time())-240}
]
json.dump(rows, open("inventory.json","w"), indent=2)
PY
python3 - <<'PY'
import json,time
r=json.load(open("inventory.json")); now=int(time.time()); errors=[]; ids=set()
for x in r:
  if x["clusterId"] in ids: errors.append("duplicate clusterId: "+x["clusterId"])
  ids.add(x["clusterId"])
  missing=[k for k in ("ownerTeam","trustZone","failureDomain","desiredRevision","connectivity","maxStatusAgeSeconds") if not x.get(k)]
  if missing: errors.append(x["clusterId"]+" missing "+",".join(missing))
  if now-x["observedAt"] > x["maxStatusAgeSeconds"]: errors.append(x["clusterId"]+" stale status")
print("members=",len(r),"errors=",len(errors)); print("\n".join(errors))
raise SystemExit(bool(errors))
PY
```

### 预期结果

脚本应报告 `members=2 errors=1`，唯一错误为 `edge-023 stale status`；第二条命令因此返回非零。将其 `maxStatusAgeSeconds` 改为 300 后，错误为 0；把第二个成员 ID 改成 `edge-017` 后，应新增 duplicate 错误。该实验证明库存身份、必填策略与 freshness 是独立门禁。

### 清理

```bash
cd ..
rm -rf fleet-lab
```

## 常见误区与排障

| 现象 | 首先检查 | 判断 |
|---|---|---|
| 同一成员出现两份 Application | `clusterId`、destination 与 target key | 库存身份重复或 generator key 不唯一 |
| 绿色状态长期不变 | `observedAt`、max age、连接和上报日志 | UI 可能在显示 stale snapshot |
| 某区域同时失联 | DNS、出口、CA、控制面 shard | 检查共同 failure domain，不逐台轮换 RBAC |
| Application 生成面过大 | generator 基数、policy 命中数 | 变更应分批；空集不能默认删除全部 |
| 应用团队获得非预期权限 | inventory owner、AppProject、Secret RBAC | 重新划分平台/团队控制权 |

## 自测题

<details markdown="1"><summary>1. inventory 和 target state 的区别是什么？</summary>inventory 描述成员与属性；target state 是 inventory、policy、overlay 在某个 revision 下展开出的该成员部署结果。</details>
<details markdown="1"><summary>2. 同一 AZ 一定是同一 trust zone 吗？</summary>不一定。AZ 是故障相关性，trust zone 取决于身份、凭据和允许权限，可相交但不能互代。</details>
<details markdown="1"><summary>3. 状态绿色为何还要 freshness？</summary>绿色只表示最后一次评估值；若长时间未更新，可能不再代表当前 live state。</details>
<details markdown="1"><summary>4. ApplicationSet controller 会执行目标集群 sync 吗？</summary>不会；它生成 Application，Argo CD application-controller 才读取 live、比较并同步。</details>

## 延伸阅读与参考资料

- [Argo CD v3.5 Architecture](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/architecture/) — 组件职责与 controller/repo-server 边界。
- [Argo CD v3.5 ApplicationSet](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/application-set/) — generator、template 与多 cluster target。
- [Argo CD v3.5 Declarative Setup](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/#clusters) — 声明式 cluster Secret。
- [Argo CD v3.5.0 `util/db/cluster.go`](https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/util/db/cluster.go) — 固定源码中的集群读取入口。

## 下一篇预告

下一篇比较集中式 push 与 Argo CD Agent pull，沿连接方向、凭据、状态运输、reconcile 位置、断线缓存和恢复协议逐项验收。
