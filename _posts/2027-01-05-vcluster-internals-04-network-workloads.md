---
layout: post
title: "vCluster 内部原理 · 第4篇：数据路径、网络与工作负载"
date: 2027-01-05
author: yucheng YAN
tags: ["vcluster-internals", "vCluster", "networking", "Pod", "Service", "DNS", "storage"]
series: "vcluster-internals"
series_title: "控制面隔离与多租户——vCluster 内部机制"
series_order: 4
description: "沿着虚拟 Pod 到宿主 Pod、Service/DNS/Ingress、节点表示、存储类与准入控制器的数据路径理解 vCluster 0.38，避免把虚拟控制面能力误当宿主数据面能力。"
---

## 学习目标

- 从虚拟 Deployment/Pod 追踪到宿主 namespace 中的物理 Pod 和 Service。
- 说明 Pod 运行、调度、虚拟 Node 表示与宿主 worker 的关系。
- 区分虚拟 Service/DNS/Ingress 与宿主 CNI、Service 实现、Ingress controller 的边界。
- 核对 storage class、network policy、admission/webhook 和外部 controller 的归属。
- 完成一组只依赖宿主与虚拟 context 的通用可达性实验，并保留映射证据。

## 前置知识

需要理解 Kubernetes Pod、Service、EndpointSlice、DNS、Ingress、PVC 和 admission。基线固定为 **vCluster v0.38.0**；写作时官方最新稳定版为 **v0.38.1**。其官方 changelog 在 0.38.0 后修复 kubelet proxy 子路径匹配、Pod 已设置 nodeName 时应用节点选择器、syncer 跳过属于其他虚拟对象的宿主对象，以及 EndpointSlice 重同步；这些补丁会改变边缘行为，但不改变本文的双 API 数据路径。全文只讨论已确认的 0.38 配置，并把节点、Ingress、Gateway、存储类等可选同步标为**版本与拓扑依赖**。本文固定源码全部来自 `v0.38.0` tag；官网页面只用于对照当前 0.38 文档。

## 引子

在虚拟 API 执行 `kubectl get pod`，得到的是租户语义对象；真正占用节点 CPU、内存、网络 namespace 和容器运行时的物理 Pod 位于宿主集群。二者由 syncer 的翻译、名称映射和状态回写连接，但不等于同一个 API object。

这一区分解决三个常见错觉：虚拟 API 出现了 Pod，不代表 kubelet 已拉取镜像；Service DNS 成功，不代表宿主域名也能解析；虚拟控制面安装了 admission 配置，也不代表它会拦住 syncer 在宿主 API 上的写入。

## 正文

### 共享节点上的物理数据路径

```mermaid
flowchart LR
  D[虚拟 Deployment] --> C[虚拟 controller-manager]
  C --> P[虚拟 Pod]
  P --> S[vCluster syncer]
  S --> HP[宿主 namespace 里的物理 Pod]
  HP --> SCH[宿主 scheduler]
  SCH --> N[宿主 kubelet / 节点]
  N --> RT[宿主 CNI / runtime / CSI]
  N -.status.-> S
  S -.status.-> P
```

v0.38.0 的默认 `sync.toHost.pods.enabled=true`。Pod syncer 在创建宿主对象前执行名称/namespace、node selector、schedulerName、secret 引用和安全限制等翻译；宿主 Pod 被创建之后，宿主 scheduler 才分配 Node，状态再映回虚拟 Pod。源码还会在指定 node 不存在于虚拟集群时暂不同步，因此 Node 表示会参与调度语义。

默认 k8s distribution 的 control-plane scheduler 在配置中是禁用状态；shared-nodes 场景通常让宿主 scheduler 调度物理 Pod。若开启 virtual/hybrid scheduling，规则不同，而且宿主仍最终决定实际节点执行。任何关于“谁调度”的结论必须记录 `pods.hybridScheduling`、虚拟 scheduler 和具体 Pod 的 `spec.schedulerName`，不能只看 `kubectl get nodes` 的结果。

### Pod、Node 是映射，不是宿主 API 的完整副本

v0.38.0 默认 `sync.fromHost.nodes.enabled=false`。官方 0.38 docs 说明：未同步真实 Node 时，虚拟 API 对已承载 Pod 的节点可能只显示 pseudo node；只有节点名真实，其他信息可能是生成值。没有 Pod 使用某节点后，这个表示可以被删除。

若启用 node sync，vCluster 默认只显示实际承载该 vCluster Pod 的宿主节点；配置 `selector.all=true` 才能看到更大节点集合。源码的 `shouldSync` 还会在仅有选择器时执行筛选；`SyncToVirtual` 创建同名的虚拟 Node，并同步状态、标签/污点等经过转换后的字段。它不是复制宿主 Node 供租户 kubelet 使用，更不能让虚拟 Node 直接发起注册。

共享节点下，真实 Node 信息本身可能泄露镜像、地址、拓扑或 kubelet 观察面。0.38 当前文档把 `proxyKubelets`、`clearImageStatus` 和节点 IP 脱敏列为治理选项。`sync.fromHost.nodes.enabled=true` 增加宿主 cluster role 权限，`syncBackChanges=true` 又可能把虚拟侧 label/taint 变更写回宿主，应只在明确需要时启用。

| 对象/能力 | 虚拟侧看到什么 | 宿主侧真正发生什么 |
|---|---|---|
| Deployment | 虚拟 controller 创建 ReplicaSet/Pod | Deployment 通常仍只在虚拟控制面，宿主看到的是翻译后的 Pod |
| Pod | 租户名称、namespace、状态视图 | 物理名称/namespace、宿主 scheduler、kubelet 和 runtime 执行 |
| Node | pseudo node，或按配置同步的有限真实 Node 视图 | 原始宿主 Node；租户不能借映射新增物理 worker |
| Service/EndpointSlice | 正常租户 DNS 服务语义 | 被翻译成宿主 Service/EndpointSlice；kube-proxy/CNI/eBPF 实现数据面 |
| Ingress | 默认只是租户 API 对象 | 默认 `enabled=false`；只有开启同步后宿主 ingress controller 才接管翻译对象 |
| PVC/PV | 租户 PVC 状态，PV 可受同步规则限制 | CSI、StorageClass、卷绑定和底层 PV 由宿主控制器完成 |

### Service、DNS 与 CNI 的边界

v0.38.0 默认同步 Service、Endpoints、EndpointSlice；这使虚拟 Pod 可以使用虚拟 ClusterIP 和服务 DNS。syncer 修改宿主 Service 的 identity/namespace，但数据包仍由宿主网络实现（CNI、kube-proxy、eBPF 或其他 Service 实现）转发。vCluster 不是替代 CNI，也不会仅因为虚拟 Service CIDR 相同就实现一套独立网络平面。

同一虚拟集群 Pod 到 Pod/Service 的基础连通由宿主共享网络和 vCluster DNS 提供。访问宿主 Service、另一虚拟集群 Service 并非自动开放：官方 0.38 文档要求使用 `replicateServices` 或 `resolveDNS` 映射，并将映射结果与 NetworkPolicy 结合验证。映射只解决应用进程的 DNS/Service 名称；kubelet 拉镜像时，容器运行时使用节点 DNS，不会借用 Pod 内 CoreDNS。镜像 registry 需要单独的节点/registry 网络方案。

NodePort、LoadBalancer 和 ExternalIP 的结果也由宿主决定。虚拟 Service 的 type 会映射成物理 Service 后，宿主 LB controller 从自己的地址池分配地址；虚拟 ClusterIP 并不是从外部可直接访问的物理 IP。多租户共享 host 时，地址池、公开 IP、端口配额和 `loadBalancerIP` 必须经过宿主 admission/策略治理。

### Ingress 与 Gateway：对象同步不是控制器迁移

v0.38.0 默认 `sync.toHost.ingresses.enabled=false`，开关只会让匹配的 Ingress 被改写到宿主；Ingress controller 仍运行在宿主，并按宿主 IngressClass、annotation、hostname 冲突规则行事。官方 0.38 docs 提醒：hostname 和 `spec.ingressClassName` 默认不会被自动限定在租户内，单一共享 ingress controller 可能让一个租户声明别人使用的 host/class。

启用同步后，宿主 admission/webhook 看到翻译后的对象，也会在真实 CREATE/UPDATE 处拒绝它。一个虚拟 Ingress 留在 API 中但宿主没有对应对象，首先应检查 syncer 日志、宿主 Validating/MutatingWebhookConfiguration、证书 caBundle 和 webhook service，而不是重建 vCluster CoreDNS。Gateway API 的 0.38 配置包含 HTTPRoute、Gateway、TLSRoute 等可选开关，但它仍是资源同步，宿主 Gateway controller 才编程数据面。

### 存储类、网络类与控制器归属

v0.38.0 默认 PVC 同步开启；`sync.fromHost.storageClasses=auto` 会按场景从宿主导入类，`sync.toHost.storageClasses`、PV 同步则默认关闭。`auto` 表示由配置/能力判断，不保证跨 StorageClass、CSI 版本和 private/shared nodes 一致。租户声明 PVC 后，真正的 provisioner、volume attachment、snapshot controller 与节点挂载由宿主 CSI stack 执行；虚拟控制面不应拥有宿主节点的挂载目录。

网络策略同样要分层：`sync.toHost.networkPolicies` 默认关闭，启用时翻译后的规则由宿主 CNI enforcement；虚拟 API 显示 NetworkPolicy 不能证明宿主 CNI 支持该规则。Ingress Class、GatewayClass、RuntimeClass、PriorityClass 和 StorageClass 有各自 `sync.fromHost`/`sync.toHost` 配置，名称存在不代表状态、权限、controller 或设备能力已同步。

### Admission、webhook 与控制器在哪一侧

写虚拟对象至少遇到两次校验机会：

1. 虚拟 API server 的 admission、策略、RBAC、schema；
2. syncer 把宿主对象提交给宿主 API 时，宿主 admission/webhook、RBAC、quota、OPA/Kyverno 等。

例如 Pod 可以通过虚拟 API，但宿主准入可能拒绝其 translated image、securityContext、node selector 或 host labels；反之，租户 Admission Webhook 只能看到它明确覆盖的虚拟 API request，不自动审查每个宿主同步写。即使没有第二次拒绝，虚拟 controller 与宿主外部 controller 的职责也不同：virtual Deployment controller 产生 Pod，宿主 CNI/CSI/LB/ingress controller 消费已经翻译的物理对象。

因此排障顺序应是：租户对象 spec 是否正确 → syncer 是否创建 physical object → 宿主 admission/audit 是否拒绝 → physical controller 是否更新 status/endpoints → status 是否回写。只查任一侧 `get` 都只完成半条路径。

## 动手实验

以下命令只需一个宿主 context、一个已连接的虚拟 context 和 vCluster 的宿主 namespace。不要写死物理资源名，因为哈希、translator 和配置会随版本变化。

```bash
export HOST_CTX=<host-context>
export VC_CTX=<vcluster-context>
export HOST_NS=<vcluster-host-namespace>
export VNS=network-workloads-lab

kubectl --context "$VC_CTX" create ns "$VNS"
kubectl --context "$VC_CTX" -n "$VNS" create deploy web --image=nginx:1.27 --replicas=2
kubectl --context "$VC_CTX" -n "$VNS" expose deploy web --port=80 --target-port=80
kubectl --context "$VC_CTX" -n "$VNS" rollout status deploy/web --timeout=120s

kubectl --context "$VC_CTX" -n "$VNS" get deploy,rs,pod,svc,endpointslice -o wide
kubectl --context "$VC_CTX" get node -o wide
kubectl --context "$HOST_CTX" -n "$HOST_NS" get pod,svc,endpointslice -o wide
kubectl --context "$HOST_CTX" -n "$HOST_NS" get pod -o yaml | grep -E 'name:|namespace:|nodeName:|schedulerName:|vcluster'

kubectl --context "$HOST_CTX" get node -o wide
kubectl --context "$VC_CTX" -n "$VNS" get pod -o custom-columns=VIRTUAL:.metadata.name,NODE:.spec.nodeName,PHASE:.status.phase
kubectl --context "$HOST_CTX" -n "$HOST_NS" get pod -o custom-columns=PHYSICAL:.metadata.name,NODE:.spec.nodeName,PHASE:.status.phase,IP:.status.podIP
```

分别验证虚拟 DNS、跨宿主 namespace 的物理 Service，以及存储类可见性：

```bash
kubectl --context "$VC_CTX" -n "$VNS" run client --rm -i --restart=Never --image=curlimages/curl -- curl -sS -m5 http://web
kubectl --context "$HOST_CTX" -n "$HOST_NS" get svc -o wide
# 识别上面输出中 web 对应的 translated Service，放入变量后由宿主探测
export PHYSICAL_SVC=<translated-service-name>
kubectl --context "$HOST_CTX" -n "$HOST_NS" run host-client --rm -i --restart=Never --image=curlimages/curl -- curl -sS -m5 "http://${PHYSICAL_SVC}.${HOST_NS}.svc.cluster.local"

kubectl --context "$VC_CTX" get storageclass,ingressclass
kubectl --context "$HOST_CTX" get storageclass,ingressclass
kubectl --context "$VC_CTX" -n "$VNS" get networkpolicy,ingress
kubectl --context "$HOST_CTX" -n "$HOST_NS" get networkpolicy,ingress
```

若 Service 出现但请求失败，依次比较：虚拟与宿主 EndpointSlice address、Pod readiness、NetworkPolicy、宿主 Service 的 ClusterIP/selector、CNI agent 健康。不要立即重启控制面，因为这通常不会修复已翻译数据面的 selector 或网络策略。

### 预期输出与判读

- 虚拟侧应有 `web` Deployment/Service 和两个 Pod；宿主侧对应物理 Pod 常有不同名称和 namespace，而实际 `nodeName` 相同。
- 默认 node sync 关闭时，虚拟 `get node` 可能仅包含承载当前 workload 的伪节点；宿主看到完整 worker 集合。开启 sync 后仍只在许可视图范围内显示。
- `curl http://web` 成功说明租户 Pod 内 DNS、虚拟 Service 映射、宿主 Endpoint 到 Pod、网络策略这条链路此刻可达；不证明宿主外部域名可达，也不证明 kubelet 能拉取同名 registry image。
- 虚拟 Ingress/NetworkPolicy/StorageClass 的存在，不自动表示宿主 controller 已安装或已同步对应对象；同时 `get` 两侧才可判定同步阶段。

## 常见误区与排障

| 现象 | 先验证 | 处理原则 |
|---|---|---|
| 虚拟 Pod Running、业务不可达 | physical Pod/Endpoint、readiness、CNI/NetworkPolicy | 从 DNS 到 endpoint 分段探测，不把 Pod phase 当网络测试 |
| 虚拟 Node 缺字段 | `sync.fromHost.nodes` 与 pseudo node 语义 | 缺字段可能是故意投影，先确认是否真的启用真实同步 |
| Ingress 存在但流量不通 | 宿主 translated Ingress、IngressClass、webhook、controller events | 分开 API 同步、admission 和 controller reconcile |
| Service 改动未生效 | 宿主 Service selector、EndpointSlice、syncer 日志 | 比较目标端口、protocol、namespace 和 translated labels |
| PVC Pending | 虚拟/宿主 StorageClass、PVC event、CSI provisioner | 同时检查 class 默认值、volumeBindingMode、容量和准入 |

### 清理

```bash
kubectl --context "$VC_CTX" delete ns "$VNS" --wait=true
kubectl --context "$HOST_CTX" -n "$HOST_NS" get pod,svc,endpointslice,pvc -o wide
```

确认临时物理对象已随映射删除；若手动创建过 host-client 或调试 NetworkPolicy/Ingress，也要按其实际 namespace 删除，不依赖删除虚拟 namespace 自动清除未托管对象。

## 自测题

<details markdown="1">
<summary>1. 虚拟 Pod 的容器由谁最终启动？</summary>

答案：syncer 翻译并创建宿主物理 Pod，最终由宿主 scheduler、kubelet 和容器运行时启动。
</details>

<details markdown="1">
<summary>2. 未启用真实 Node sync 时，`kubectl get nodes` 的准确性如何？</summary>

答案：可能只有承载当前 Pod 的 pseudo node；除名字外的字段不能当宿主真实 Node 事实。
</details>

<details markdown="1">
<summary>3. Ingress sync 开启后，是否在每个 vCluster 内运行控制器？</summary>

答案：不必；syncer把对象写到宿主，通常由共享的宿主 Ingress controller reconcile。
</details>

<details markdown="1">
<summary>4. Pod 内 Service DNS 可达为什么不证明 kubelet 能拉镜像？</summary>

答案：Pod DNS 与节点容器运行时 DNS 是不同路径；镜像解析/连接发生在宿主节点网络。
</details>

## 延伸阅读与参考资料

官方资料（写作时对照 v0.38.1）：

- [Networking](https://www.vcluster.com/docs/vcluster/configure/networking)
- [Services synchronization](https://www.vcluster.com/docs/vcluster/configure/sync/to-host/networking/services)
- [Ingress synchronization](https://www.vcluster.com/docs/vcluster/configure/sync/to-host/networking/ingresses)
- [Nodes from the control-plane cluster](https://www.vcluster.com/docs/vcluster/configure/sync/from-host/nodes)
- [Resolve DNS](https://www.vcluster.com/docs/vcluster/configure/networking/resolve-dns)
- [Replicate services](https://www.vcluster.com/docs/vcluster/configure/networking/replicate-services)
- [Architecture](https://www.vcluster.com/docs/vcluster/overview/architecture)

固定 v0.38.0 源码：

- [`config/values.yaml`](https://github.com/loft-sh/vcluster/blob/v0.38.0/config/values.yaml)
- [`pods/syncer.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/pods/syncer.go)
- [`nodes/syncer.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/nodes/syncer.go)

未验证项：本文没有声称任意 CNI、CSI、Ingress、Gateway 或 webhook 实现支持相同字段；这些能力必须在选定拓扑的 v0.38 配置、controller 版本和 e2e 场景中单独验证。

## 下一篇预告

下一步可把“对象映射”和“故障域”合并成一张运维矩阵：每类资源谁是权威、谁同步、谁执行、谁准入、状态如何回写，以及控制面故障时数据面还能保留多久。
