---
layout: default
title: Fleet 规模的 GitOps——边缘集群与控制面工程
series: fleet-gitops
series_title: Fleet 规模的 GitOps——边缘集群与控制面工程
---

# Fleet 规模的 GitOps——边缘集群与控制面工程

这个系列把 Kubernetes 控制器、Argo CD、FRP 与 vCluster 放回同一工程问题中：多个边缘集群如何在不稳定网络、不同信任域和有限人力下保持声明式交付。前置系列的目标是理解组件；本系列的目标是建立可审计的边界、故障域、迁移顺序和运行证据。

## 7 步学习路径

1. **建立 Fleet 模型**：定义 cluster、workload、controller、Git、registry、状态与身份的权威来源。
2. **比较连接方向**：区分控制面主动访问 API 的 push、工作负载主动上报的 pull，以及只负责传输的隧道。
3. **划分控制面**：用 project、RBAC、instance、vCluster 和 worker node 模型表达 API/权限/资源生命周期边界。
4. **设计状态新鲜度**：分别测量 render、compare、live reconcile、中央汇聚与断链恢复，避免旧状态伪装为当前成功。
5. **管理凭据与控制器**：最小化 Git、registry、cluster、agent、隧道凭据，并规划 sharding、容量、升级和故障接管。
6. **约束删除与 blast radius**：对 selector、count、dry-run、finalizer、自动 prune 和分批窗口设置硬门。
7. **迁移并验收**：从只读证据出发，经过 1 个集群、5%、25% 到全量，完成断链、轮换、删除、回滚与 SLO runbook 演练。

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "fleet-gitops" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 核心术语

- **fleet / inventory**：fleet 是受管集群及其身份、网络、控制和观测关系；inventory 只记录成员身份与静态属性，不表示部署动作。
- **desired state / failure domain**：desired state 是 Git 承诺的目标；live/observed 是 API 事实与带时间的观测。failure domain 是会因同一故障同时失效的区域、出口、CA、Git、镜像仓库或控制面边界。
- **push / pull / Agent**：push 是中央 controller 连接目标 API；pull 的 Agent 由 workload 主动连接 principal，并在本地 reconcile。二者都不等同于 Git 的 fetch/push，也不自动代表更高安全性或可用性。
- **status freshness / last-known state / Unknown**：freshness 判断最近一次成功观测是否过期；last-known state 保留旧结论及时间；Unknown 表示当前无法判断，不能改写成 Healthy 或 Degraded。
- **long-lived watch / cache cost**：LIST/WATCH 与 controller cache 持续消耗内存、连接、API 配额和事件处理能力；cache 可重建且可能陈旧，不能充当 live truth。
- **retry / backoff**：重试只在明确幂等语义后进行；退避、抖动、次数上限和停止窗口用于防止重试风暴，也不提供 exactly-once 保证。
- **TokenRequest / rotation / revocation**：TokenRequest 产生受 audience、有效期约束的短期身份；rotation 先引入并验证新凭据；revocation 还需关闭旧版本、绑定对象、缓存与备份，而不只是删除 cluster Secret。
- **ApplicationSet generators**：generator 把 Cluster、Git 或组合输入展开为 Application 参数集；template 只渲染，application-controller 才负责 compare/sync。
- **preserveResourcesOnDeletion**：删除生成的 Application 时通过移除资源 finalizer 保留工作负载，但它不阻止 ownerReference 级联删除 Application，也不替代删除审查。
- **safe rollout / canary / blast radius**：按 1 个集群、比例或可控窗口分批；canary 必须通过 freshness、健康、业务探针和错误预算门槛，任一变更的影响面与停止条件要提前量化。
- **sharding / cache / repo-server / queue**：按 cluster 分 shard 限制 controller ownership；容量分别看 cache/watch、repo-server 渲染、reconcile/sync 队列、Git 与目标 API 限速，不能只数副本或 Application。
- **SLO**：分别度量 render、compare、sync、本地 reconcile、状态 age、重连和凭据轮换，并按 cluster、Application、shard 与 error family 分桶。
- **trust / credential boundaries**：把控制信道、Kubernetes、Git、registry、Agent、FRP 与用户身份的信任和凭据分层，限制谁可读 Secret、谁可写目标、每份凭据的权限与 TTL。
- **reference architecture**：A 为分片集中 push，B 为 Agent pull 加边缘本地控制器，C 为按信任域分区的独立控制面；vCluster 隔离控制面 API，FRP 只补明确端口传输，都不是万能替代。

## 阅读建议

先完成《Kubernetes 控制器模式与声明式 API》，再阅读《Argo CD 从会用到懂原理》和《隧道与零信任连接——FRP、SNI、TLS 与边缘接入》。涉及 vCluster 的部分只要求了解“虚拟控制面与共享或专用 worker”的区别；不把任何组件组合写成唯一标准架构。
