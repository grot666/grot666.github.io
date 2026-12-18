---
layout: default
title: 控制面隔离与多租户——vCluster 内部机制
series: vcluster-internals
series_title: 控制面隔离与多租户——vCluster 内部机制
---

# 控制面隔离与多租户——vCluster 内部机制

这个系列从控制面与数据面的边界切入，解释 vCluster 如何在共享宿主集群上提供近似独立 Kubernetes 集群的 API 体验。内容将逐步分析虚拟控制面、资源同步、身份与权限、网络和存储边界，以及在多租户环境中可行的隔离方式与工程取舍。

## 学习路径

1. 建立心智模型：区分宿主集群、虚拟集群、控制面和工作负载数据面
2. 理解请求路径：追踪客户端请求如何经过虚拟 API Server、控制器和同步组件
3. 分析资源同步：比较宿主资源与虚拟资源的名称、状态及生命周期映射
4. 划定身份边界：理解 kubeconfig、ServiceAccount、RBAC、证书与命名空间隔离
5. 评估数据面依赖：分析网络、存储、节点与集群级资源的共享范围
6. 设计多租户方案：选择隔离等级，规划观测、配额、升级和故障域

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "vcluster-internals" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 术语与概念

- **虚拟控制面**：为租户提供独立 Kubernetes API、RBAC、CRD 与控制器生命周期的一组控制面组件，不等于独立节点或内核。
- **宿主集群**：运行 vCluster 控制面与翻译后工作负载的实际 Kubernetes 集群；其 API、节点、网络和存储仍可能是共同故障域。
- **syncer（同步器）**：在租户 API 与宿主 API 之间执行受控的对象转换、创建、更新、删除和状态回传。
- **转换与 namespace 映射**：把虚拟名称、namespace、引用与状态改写为宿主身份，例如将多个虚拟 namespace 的对象集中到租户专属宿主 namespace。
- **同步资源 / 非同步资源**：Pod、Service、PVC 等执行对象按配置同步；Deployment、ReplicaSet、CRD 等通常留在虚拟控制面调谐，不会自动复制到宿主。
- **虚拟 Pod / 物理 Pod**：前者是租户 API 中的声明与状态投影，后者是宿主中占用节点、运行时和网络资源的翻译对象。
- **控制面存储**：保存租户 API 权威状态的 Backing Store，如嵌入式数据库、etcd 或外部数据库；不同于宿主对象存储和 PV 中的应用数据。
- **HA**：不仅是增加 control-plane 副本，还要求 Backing Store 共享/仲裁、持久卷、选举和故障域共同成立。
- **Service / DNS / 网络**：租户保留 Service 与 DNS 语义，但数据转发、解析链路与策略执行仍依赖宿主 CNI、CoreDNS、kube-proxy/eBPF 等组件。
- **scheduler / Node**：shared-nodes 下通常由宿主 scheduler 决定物理 Pod 所在节点；租户看到的 Node 可能是真实节点的有限投影或伪节点。
- **工作负载（workload）**：容器、Pod、网络、存储及其运行时状态；租户 API 可用并不代表物理工作负载已经就绪。
- **隔离边界**：API/RBAC、同步权限、宿主准入、内核与节点、网络和存储各自构成不同边界，不能只以独立 API 或 namespace 判断安全性。
- **多租户 / noisy neighbor**：共享节点会在 CPU、内存、API、网络、存储和容量上互相争用，需要 quota、requests/limits、优先级与节点分片治理。
- **多控制器 / SSA 冲突**：GitOps、HPA、operator、syncer 或策略控制器可能写同一对象；SSA 的 `managedFields` 用来确认字段所有者，冲突应先划分归属而非强制覆盖。
- **备份 / 升级**：控制面快照、应用数据备份、CRD/schema、映射关系与恢复演练要分别处理；升级也应固定版本并按控制面、同步契约和工作负载分阶段验证。
- **选型决策**：只需命名空间隔离时优先 namespace；需独立 API/CRD 且可接受共享节点时考虑 vCluster；要求更强运行时或故障域隔离时选择私有节点或完整独立集群。

## 前置知识

建议先理解 Kubernetes API、Namespace、Pod、Deployment、Service、RBAC、controller 与 reconcile 循环；能够使用 `kubectl` 查看资源、事件和日志即可开始。如果已经阅读《Kubernetes 控制器模式与声明式 API》，会更容易理解 vCluster 的状态转换与同步过程。

## 与 Kubernetes 和 Argo CD 的关系

vCluster 复用 Kubernetes API 约定，为租户提供独立的声明式管理入口，但工作负载仍可能运行在共享宿主集群之上，因此 API 隔离、调度隔离和运行时隔离需要分别评估。

Argo CD 可以把 vCluster 视作一个普通的目标 Kubernetes 集群，通过 kubeconfig 或集群凭据交付声明式清单；vCluster 则负责将虚拟集群中的对象映射到宿主环境。建议先建立《Argo CD 从会用到懂原理》中的组件、权限和同步模型，再进一步判断集中式 GitOps、租户级 Argo CD 或混合模式的管理边界。
