---
layout: post
title: "控制面隔离与多租户——vCluster 内部机制 · 第1篇：虚拟控制面模型"
date: 2027-01-02
author: yucheng YAN
tags: ["vcluster-internals", "vCluster", "Kubernetes", "multitenancy", "control-plane"]
series: "vcluster-internals"
series_title: "控制面隔离与多租户——vCluster 内部机制"
series_order: 1
description: "从 namespace、vCluster 与独立集群的边界出发，拆解虚拟 API Server、独立存储、syncer 和宿主承担的职责。"
---

## 学习目标

- 分清 namespace、vCluster 和完整独立集群分别隔离了什么，以及各自共享了什么。
- 画出“租户 API → 虚拟控制面存储 → syncer → 宿主 API/节点”的控制路径。
- 判断 API Server、controller-manager、scheduler、Backing Store 和用户工作负载分别由谁运行。
- 在一次性的 kind 集群中从宿主和租户两个 kubeconfig 观察同一 Pod 的两种身份。

## 前置知识

需要理解 Pod、Deployment、namespace、RBAC、kubeconfig 和 Kubernetes controller。本文的实现基线固定为 **vCluster v0.38.0**；截至 2026-12-18，我核对了当时已打开的官方 `v0.38.1` 标签，但实验与源码链接继续钉死 v0.38.0。补丁版本可能修复镜像或控制器实现，不能仅凭二者同属 0.38 线就跨版本复用结论；发布前应重读所选镜像与 `config/values.yaml`。

下文只讨论 OSS 默认的 **shared nodes**：控制面位于现有 Kubernetes 集群，租户工作负载最终落到该集群的节点。private nodes、独立二进制或 Docker 运行模式具有不同数据平面，不从本文自动外推。

## 引子

如果只看 `kubectl get pods`，vCluster 与普通集群几乎没有差别。租户能创建 Namespace、Deployment、CRD 和 RBAC，也有自己的 API 语义；但这并不等于“宿主机上又出现了一套完整机器”。关键变化是控制面从 API 对象到存储都被租户化，工作负载则只同步必要对象到宿主，由宿主节点执行。看不见这条边界，就容易把“独立 API”误认为“独立内核”，或把宿主 namespace 当成租户 API。

## 正文

### 三种隔离模型不要只比较名称

| 模型 | 控制面与对象存储 | 节点/运行时 | 租户视角 | 典型成本与边界 |
| --- | --- | --- | --- | --- |
| namespace + RBAC | 共享同一个 API Server、etcd、CRD、admission 与全局控制器 | 共享 | 仍处于同一 Kubernetes 集群，只受 namespace/RBAC 范围约束 | 开销最低，但无法给租户独立 CRD 版本、集群级策略和控制面生命周期 |
| vCluster shared nodes | 每个租户有独立 API 入口、RBAC/CRD 视图和 Backing Store | 宿主节点、CNI、CSI、容器运行时仍共享 | 接近普通独立集群，使用 kubeconfig/Helm/控制器即可 | 控制面较轻，增加对象转换与同步；共享节点不是外部不可信租户的硬安全边界 |
| 独立物理集群 | 全套控制面与状态存储专属 | 可专属节点、网络和存储 | 完整集群 | 故障域与资源隔离更强，控制面、升级和容量成本也最高 |

vCluster 的价值不是给 namespace 换个名字，而是把**控制面身份**独立出来：租户可以拥有自己的 cluster-scoped API、RBAC、CRD 和准入决策，同时不必为每个租户准备一套 worker node 基础设施。[官方架构文档](https://www.vcluster.com/docs/vcluster/0.38.0/overview/architecture)将控制面位置与 worker node 模型分开，正是为了避免把两种边界混成一个“隔离级别”。

### 虚拟控制面是一条真实的 Kubernetes API 路径

```mermaid
flowchart LR
  U[租户 kubectl / Helm / controller] --> VA[vCluster API Server]
  VA <--> S[(专属 Backing Store)]
  VA <--> VCM[虚拟 controller-manager / API 组件]
  VA --> SY[syncer]
  SY <--> HA[宿主 API Server]
  HA --> HN[宿主节点 / kubelet / CNI / CSI]
  HN --> HP[真实物理 Pod]
  HP -.status.-> SY
  SY -.status.-> VA
```

请求先到 vCluster API Server，而不是宿主 API Server。v0.38.0 默认 Backing Store 是嵌入式 SQLite；也可选择嵌入/部署 etcd 或外部数据库。这里保存的是租户 API 对象。宿主仍有自己的 API Server 和 etcd，但那套存储保存的是 vCluster 控制面 Pod、Service、PVC，以及同步后的物理对象，不保存一份同构的“租户整集群数据库”。[v0.38 官方存储说明](https://www.vcluster.com/docs/vcluster/0.38.0/overview/storage)明确区分控制面状态与工作负载数据。

v0.38 默认部署通常由一个 control-plane StatefulSet 承载 K3s/Kubernetes 控制面进程及 vCluster syncer；`controller-manager` 在租户 API 内运行，负责把租户 Deployment 变成 ReplicaSet、Pod。具体进程组合、镜像和挂载由版本固定的 chart 决定，本文不把某次 Pod 内进程清单当作所有 distro 的永久事实。固定源码入口可见 [`chart/templates/statefulset.yaml`](https://github.com/loft-sh/vcluster/blob/v0.38.0/chart/templates/statefulset.yaml)与 [`cmd/vcluster/cmd/start.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/cmd/vcluster/cmd/start.go)。

### 宿主承担物理执行，租户仍保存声明真相

以 Deployment 为例，租户提交 Deployment；虚拟 controller-manager 创建虚拟 ReplicaSet 和 Pod。syncer 只把需要物理执行或通信的对象转换后写入宿主 API。宿主 scheduler、kubelet、CNI 和 CSI 处理物理 Pod、网络与卷，syncer 再把必要状态带回租户 Pod。

因此观察者必须先标明 API 上下文：租户中的 `default/web-abc` 是用户身份；宿主中的 `tenant-a/web-abc-x-default-x-tenant-a` 是同一逻辑工作负载的物理身份。名称通常改变，namespace 被压到宿主中的一个租户 namespace，UID、resourceVersion 和 managedFields 也分别属于两套 API。只比较名称相同与否，会漏掉同一个逻辑对象已被转换。

宿主可见资源通常包括：vCluster 控制面 Pod/StatefulSet、Service、Backing Store PVC、配置 Secret，以及被同步的 Pod、Service、Endpoint、ConfigMap、Secret 和 PVC。租户还看得到但不必复制到宿主的对象包括 Deployment、ReplicaSet、CRD、RBAC 以及其他只负责虚拟控制面调谐的对象。第二篇会给出 v0.38.0 默认同步集合的精确边界。

### 独立控制面不等于独立物理故障域

控制面故障与工作负载故障必须分开验证。租户 API 不可用时，宿主上已经运行的物理 Pod 可能仍在；宿主 Node 或 CNI 故障时，租户控制器可能一直声明“期望运行”，但 Pod 无法就绪。若多个 vCluster 都运行在同一宿主，它们的控制面存储是逻辑隔离的，宿主 API、网络、镜像源和节点容量仍可能是共同故障域。

同理，shared nodes 提供 API、namespace/RBAC 和身份视图的隔离，并不自动获得虚拟机级内核隔离。只有根据威胁模型确认 worker node 模型、Pod Security、网络策略执行、宿主加固与存储边界，才能决定租户是否可信。vCluster 官方的 shared-nodes quick start 也把“控制面隔离”与“节点共享”写成同一模型中的两条事实，而不是把“看起来像集群”等同于完全独立。

### 从一个声明追到两个 API

排障时可固定一个 Deployment，分别记录租户和宿主六类字段：API endpoint、kubeconfig context、group/version/kind、namespace、name、UID。租户 Deployment 和 ReplicaSet 证明控制面正在调谐；宿主物理 Pod 证明同步器已把执行请求交给宿主 API；宿主 Pod condition 则证明 scheduler、kubelet 和网络是否完成。六个字段不完整时，截图里出现两个“同名”资源，结论很可能仍然无法复现。

控制面只返回成功创建，不能证明 Pod 真会启动。例如租户能够接受 Deployment YAML，却可能因为宿主 admission 拒绝物理 Pod、镜像拉取失败、StorageClass 缺失或网络策略不允许 DNS 查询而永远 Pending。若此时只重启 vCluster API Server，已经越过了真正失败的边界。应先确认虚拟 Pod 是否存在，再确认宿主物理 Pod 是否存在，最后分别阅读宿主调度事件、kubelet/container runtime 与 CSI/CNI 证据。

反方向也一样。`kubectl rollout status` 在租户看到 Ready，说明 syncer 已把需要的物理状态回投到租户 API，不表示宿主整个集群没有容量告警。租户控制面仍需观察自己的 API 延迟、Backing Store、controller-manager 队列和 webhook；平台侧还需观察宿主 API、节点容量、quota、镜像仓库与公共控制器。两组告警不能由“所有 Pod Running”互相代替，因为它们的故障域和恢复动作不同。

一个可靠的判断习惯是先问“这个字段由谁生产”：副本数与 Pod template 通常来自租户声明；宿主 scheduler 写出物理 `nodeName`/调度结果；kubelet 与宿主控制器产生部分 status；syncer 决定租户侧可见哪些投影。若某字段一方改变后另一方没有变化，应先核对它是否属于同步白名单，而不是假定 vCluster 应复制整个 Kubernetes 对象。

## 动手实验

实验只创建临时 kind 集群 `vc-model-01`。先确认 Docker 可从 WSL 访问；以下固定 Linux amd64 客户端到 v0.38.0，并禁止覆盖已有同名 kind 集群。

{% raw %}
```bash
set -euo pipefail
command -v docker kind kubectl curl >/dev/null
if kind get clusters | grep -qx 'vc-model-01'; then exit 1; fi
kind create cluster --name vc-model-01 --image kindest/node:v1.34.0 --wait 120s
mkdir -p "$HOME/.local/bin"
curl -fsSL -o "$HOME/.local/bin/vcluster" \
  https://github.com/loft-sh/vcluster/releases/download/v0.38.0/vcluster-linux-amd64
chmod +x "$HOME/.local/bin/vcluster"
export PATH="$HOME/.local/bin:$PATH"
vcluster version
vcluster create tenant-a --namespace tenant-a --connect=false
kubectl -n tenant-a wait --for=condition=Ready pod/tenant-a-0 --timeout=180s
vcluster connect tenant-a --namespace tenant-a --print > tenant-a.kubeconfig
```
{% endraw %}

现在分别观察两个 API。宿主中应看到 vCluster control-plane Pod、Service、StatefulSet/PVC；租户 API 中应只看到 Kubernetes 标准视图，而看不到 `tenant-a-0` 这个宿主控制面 Pod。

{% raw %}
```bash
kubectl -n tenant-a get pod,statefulset,service,pvc
KUBECONFIG=tenant-a.kubeconfig kubectl get ns
KUBECONFIG=tenant-a.kubeconfig kubectl get pod -A

KUBECONFIG=tenant-a.kubeconfig kubectl create deployment web --image=nginx:1.27-alpine
KUBECONFIG=tenant-a.kubeconfig kubectl rollout status deployment/web --timeout=120s
VIRTUAL_POD=$(KUBECONFIG=tenant-a.kubeconfig kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.name}')
echo "virtual=$VIRTUAL_POD"
kubectl -n tenant-a get pod,service
kubectl -n tenant-a get deployment,replicaset
```
{% endraw %}

**预期结果**：租户看到名为 `web-…` 的 Pod 与 Deployment；宿主 `tenant-a` namespace 看到改名后的物理 Pod，但没有名为 `web` 的 Deployment/ReplicaSet。宿主控制面仍由 `tenant-a-0` 等资源表示。若宿主还能看到 `Deployment/web`，说明命令可能仍指向租户 kubeconfig 或同步边界与实验基线不同，不应直接认定为功能失败。

**清理**：先删除租户再删除 kind 集群，确保临时 kubeconfig 不残留。

```bash
vcluster delete tenant-a --namespace tenant-a --ignore-not-found
kind delete cluster --name vc-model-01
rm -f tenant-a.kubeconfig
```

## 常见误区与排障

- **误区：vCluster 就是一个 namespace。** 排障：比较两个 kubeconfig 的 `/api`、CRD 与 cluster-scoped RBAC；只做 namespace 隔离时这些仍指向同一 API/存储。
- **误区：宿主看不到 Deployment，所以创建失败。** 排障：先在租户 API 查看 Deployment、ReplicaSet；只需确认被同步的物理 Pod 在宿主出现，并把 API context 作为证据写入命令。
- **误区：所有租户对象都会在宿主出现。** 排障：对照同步配置与 `v0.38.0/config/values.yaml`，默认同步集合是资源特定的，controller-manager 的中间对象通常仅存在于租户。
- **误区：Pod Ready 证明控制面独立存储健康。** 排障：重启控制面并观察对象是否仍从租户 Backing Store 恢复；运行状态与控制面持久化是两个验证面。
- **误区：版本号同为 0.38 就能照搬。** 排障：固定 chart、CLI、控制面镜像与源码标签，记录 v0.38.0/v0.38.1 的补丁差异后再复测。

## 自测题

<details markdown="1">
<summary>自测 1：为什么 namespace 隔离不能给租户独立 CRD 生命周期？</summary>

CRD 是集群级资源，namespace 中的租户仍共享同一 API Server、Discovery、CRD 版本和 admission。一个租户升级 CRD 会影响整个宿主 API，而 RBAC 只限制谁能操作资源，不能复制整套 API 控制面。
</details>

<details markdown="1">
<summary>自测 2：宿主与租户都能看到 Pod，谁是控制面中的声明真相？</summary>

租户 API 中的 Pod 是用户控制面身份和状态投影；宿主 Pod 是被转换后的物理执行对象。两者 UID/resourceVersion 不相同，排障必须带上 kubeconfig、namespace、name 和 API 来源。
</details>

<details markdown="1">
<summary>自测 3：为什么宿主可能没有 Deployment，却仍能运行 Pod？</summary>

vCluster 内的 controller-manager 已把 Deployment 调谐成虚拟 ReplicaSet/Pod；shared-nodes 默认把 Pod 同步给宿主执行，而 Deployment 控制逻辑留在租户控制面。
</details>

<details markdown="1">
<summary>自测 4：SQLite 是存什么数据的？</summary>

它是租户虚拟 Kubernetes API 对象的独立 Backing Store；宿主控制面对象和实际持久卷数据不属于这同一层。默认 SQLite 适合单副本开发测试，HA 要使用文档支持的其他 Backing Store。
</details>

## 延伸阅读与参考资料

- [vCluster v0.38：What is vCluster?](https://www.vcluster.com/docs/vcluster/0.38.0/overview/what-is-vcluster)
- [vCluster v0.38：Architecture](https://www.vcluster.com/docs/vcluster/0.38.0/overview/architecture)
- [vCluster v0.38：Storage](https://www.vcluster.com/docs/vcluster/0.38.0/overview/storage)
- [vCluster v0.38：Shared nodes quick start](https://www.vcluster.com/docs/vcluster/0.38.0/get-started/shared-nodes)
- [vCluster v0.38.0 固定源码：StatefulSet chart](https://github.com/loft-sh/vcluster/blob/v0.38.0/chart/templates/statefulset.yaml)
- [vCluster v0.38.0 固定源码：启动入口](https://github.com/loft-sh/vcluster/blob/v0.38.0/cmd/vcluster/cmd/start.go)
- [vCluster v0.38.1 官方标签](https://github.com/loft-sh/vcluster/tree/v0.38.1)

## 下一篇预告

下一篇进入 syncer：给出 v0.38.0 默认启用与关闭的对象集合，拆解名称/namespace 转换、Pod 与工作负载身份、Secret/ConfigMap/PVC/Service 引用，以及宿主控制器修改同步对象时的冲突边界。
