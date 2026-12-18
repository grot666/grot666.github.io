---
layout: post
title: "控制面隔离与多租户——vCluster 内部机制 · 第2篇：syncer 同步边界"
date: 2027-01-03
author: yucheng YAN
tags: ["vcluster-internals", "vCluster", "Kubernetes", "syncer", "multitenancy"]
series: "vcluster-internals"
series_title: "控制面隔离与多租户——vCluster 内部机制"
series_order: 2
description: "固定 vCluster v0.38.0 的默认同步集合，解释名称与 namespace 转换、跨 API 引用、物理身份和宿主控制器冲突。"
---

## 学习目标

- 逐项说出 v0.38.0 shared-nodes 默认从租户同步到宿主、从宿主导入到租户的资源。
- 区分 Deployment、ReplicaSet 等虚拟控制对象与 Pod 等物理执行对象。
- 解释 Pod、Service、Secret、ConfigMap、PVC 引用在名称与 namespace 改写后的仍然可用原因。
- 观察宿主控制器写入 status/metadata 时如何返回租户，并识别人工修改造成的冲突。

## 前置知识

先完成第 1 篇，能分清租户 kubeconfig 与宿主 kubeconfig。实现基线固定为 **vCluster v0.38.0**，实验只覆盖 OSS shared nodes。2026-12-18 已打开的最新官方标签为 v0.38.1；本文的默认值、注册器和映射算法仍引用 v0.38.0 固定源码，不能用 v0.38.1 的图表替代行为证据。文档摘要与源码配置出现的自动/条件值必须按源码读取，不能只看“默认支持”的列表。

## 引子

syncer 不是把整个租户集群做一个 API 复制。它在两个真实 API 之间建立资源级映射：哪些对象是租户控制面的声明，哪些对象需要宿主物理实现；哪些状态从宿主返回；哪些资源仅供只读观察。把它理解为“对象镜像”很快会失败：宿主没有 Deployment，却有运行中的 Pod；租户 Service 名为 `web`，宿主 Service 可能叫 `web-x-default-x-tenant-b`；一份 ConfigMap 两边都有，却有不同 UID。

## 正文

### v0.38.0 的默认同步集合要以固定配置为准

[v0.38 官方 Resource synchronization 文档](https://www.vcluster.com/docs/vcluster/0.38.0/configure/sync)描述双向概念，固定标签的 `config/values.yaml` 给出更精确的开关。shared-nodes 的默认入口如下。

| 方向 | v0.38.0 固定值 | 说明 |
| --- | --- | --- |
| 租户 → 宿主 | `pods`、`services`、`endpoints`、`endpointSlices`、`persistentVolumeClaims`、`configMaps`、`secrets` | `enabled: true`。ConfigMap/Secret 默认 `all: false`，只同步控制器判定为需要的对象，不等于无条件复制租户全部 Secret |
| 宿主 → 租户 | `events` | `enabled: true`，作为只读事件输入 |
| 租户 → 宿主 | `ingresses`、`gatewayApi`、`priorityClasses`、`networkPolicies`、`volumeSnapshots`、`volumeSnapshotContents`、`podDisruptionBudgets`、`serviceAccounts`、`storageClasses`、`persistentVolumes`、`namespaces`、`resourceClaims`、`resourceClaimTemplates` | 固定为 `false`；启用后才建立各自同步器，不能从“对象 API 存在”推断已同步 |
| 宿主 → 租户 | `configMaps`、`secrets`、`ingressClasses`、`gatewayClasses`、`gateways`、`runtimeClasses`、`priorityClasses`、`nodes`、`volumeSnapshotClasses`、`deviceClasses` | 固定为 `false`；这是只读导入，不是租户对宿主对象的写权限 |
| 宿主 → 租户 | `csiDrivers`、`csiNodes`、`csiStorageCapacities`、`storageClasses` | 源码值为 `auto`；具体是否启用取决于运行配置和集群能力，实验中不得把 `auto` 写成必然 true 或 false |

注意：v0.38 文档摘要的“默认启用”列表写出六类租户对象，而固定 `config/values.yaml` 还将 `endpointSlices.enabled` 设为 true。本文在“精确默认值”中保留 EndpointSlice，并在引用处指出这项版本敏感差异；不要为了让表格看起来简洁而删掉源码字段。[固定源码](https://github.com/loft-sh/vcluster/blob/v0.38.0/config/values.yaml)是这里的版本证据。

### “未注册”和“注册但关闭”不是同一件事

`pkg/controllers/resources/register.go` 只注册已实现的资源同步器。固定的 v0.38.0 入口包含 Pod、Service、Endpoint、EndpointSlice、Secret、ConfigMap、PVC 等，也包含一批开关关闭的可选控制器。这里没有普通 Deployment、ReplicaSet、StatefulSet、DaemonSet、Job、CronJob 控制对象的同步器：它们留在租户控制面，由租户 controller-manager 调谐；最终产生的 Pod 才进入宿主。

CRD 也有独立语义。安装 CRD 只是改变租户 API schema；自定义资源不会因为 kind 叫 “Foo” 就自动到宿主。只有显式配置自定义资源同步、字段映射和 RBAC 后，syncer 才会处理；因此“控制器运行在租户中”不等于“它能修改宿主任意资源”。[固定注册入口](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/register.go)应和具体 `vcluster.yaml` 一起核对。

### 名称和 namespace 转换形成租户与物理身份

默认单 namespace 模式把多个虚拟 namespace 的对象集中到宿主中的租户 namespace。宿主名编码原名、虚拟 namespace 和 vCluster 名，例如：

```text
虚拟 default/web-7d9c
      ↓
宿主 tenant-b/web-7d9c-x-default-x-tenant-b
```

长名称会经过安全截断/摘要逻辑，而不是简单无限拼接。v0.38.0 固定的 `SingleNamespaceHostName` 定义了 `name-x-namespace-x-vcluster` 形式，管理 label/annotation 又帮助 syncer 判断宿主对象是否归自己管理。[固定转换源码](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/util/translate/single_namespace.go)说明这种映射；读者不要自己生成名称来猜宿主对象，应根据控制面写入的 annotation 或查询 API 取得实际身份。

对象转换必须保持引用闭包。Pod 对 Secret、ConfigMap、ServiceAccount token、PVC 的引用，Service 对端点的选择，Pod 的 DNS/环境变量，都要随名称空间转换被改写。v0.38.0 的 Pod syncer/translator 会读取虚拟 Service 信息、vCluster Kubernetes/DNS Service 地址并翻译 Pod；不能只复制 Pod YAML 的 `metadata` 而保留原始引用。源码固定点见 [`pods/syncer.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/pods/syncer.go) 与 [`pods/translate.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/pods/translate.go)。

这产生一个重要结论：**身份转换不等于内容重建**。租户与宿主对象是两套 Kubernetes 身份；容器里的业务数据仍由同步后的 Secret/ConfigMap/PVC 供给。宿主管理员应用宿主 UID、宿主 name、管理 label 和 vCluster 来源 annotation 作为证据，而不是把两端 Pod 当作同一个 API 对象。

### Secret、ConfigMap、PVC、Service 如何被访问

- **Secret/ConfigMap**：默认只同步被 Pod 等对象所需的配置，并在物理 Pod 内保留可消费语义。不要在排障时 `kubectl get secret -o yaml` 打印租户密钥到日志；比较 key 名、哈希和非空字节数即可。
- **PVC**：租户 PVC 被同步到宿主，宿主 CSI 为物理卷提供存储，状态再返回租户。PV 默认不同步，不能假设租户创建 PV 会直接变成宿主任意卷来源。[v0.38 storage 文档](https://www.vcluster.com/docs/vcluster/0.38.0/overview/storage)明确给出了 shared-nodes 的 PVC 链路。
- **Service**：租户 Service、Endpoint 及需要的 EndpointSlice 同步并改名，宿主 kube-proxy/CNI 使用物理 Service 后端；租户用户仍通过原始 DNS 名访问。
- **Pod**：vCluster Pod 是控制身份，宿主 Pod 是执行身份。status 条件回写，`nodeName`、物理调度细节和宿主实现细节不能被视为租户原始声明。

同步“成功”也不是字段完全一致。Metadata 的 labels/annotations 可双向同步，但由 `vcluster.loft.sh` 前缀管理的字段不可人工接管；资源特定 status/spec 字段由 syncer 的白名单控制。未经验证的字段差异应先查 v0.38 文档表和 translator，再判断是否为 bug。

### 与宿主控制器共存：ownership 先于手工修改

宿主 scheduler、Endpoint controller、Service/LB controller、CSI 和 admission 会继续处理物理对象。它们被设计为同一个 Kubernetes 控制平面的一部分；syncer 则在租户 API 与宿主 API 之间做受限转换。人工在宿主修改 Deployment/Pod 的 selector、ownerReference、名称或 vCluster 管理 label，可能让 syncer 失去映射，或让下一次 reconcile 恢复字段。

若宿主 admission 自动增加 annotation，metadata 双向同步可能把它带回租户，这是观察到的控制器效果，不代表所有字段都回写。若两个控制器争抢同一宿主 Pod spec 字段，应先比较 managedFields、field manager 和 admission 日志，再明确一个所有权者；不要先用 force 覆盖。宿主控制器负责物理状态，租户控制器负责声明与副本，syncer 只搬运定义过的字段，三者不是可以随意互相补配置的“最后写入者”。

### 状态回流的证据顺序

一次 Pod 从创建到 Running 至少跨过四次事件：租户 API 接受对象、租户 controller 产生或更新 Pod、syncer 在宿主创建物理对象、宿主组件写入调度与运行状态。排障应按这四次事件顺序采集，而不是同时抓取全部日志。先看租户 Pod 的 `creationTimestamp`、generation、status；再按管理 annotation 找宿主 Pod；最后比较宿主 Events、scheduler/kubelet 日志和 syncer 日志。时间可能因 watch 缓存略有偏差，事件顺序比绝对时刻更重要。

如果宿主 Pod 已 Ready、租户 Pod 仍 Pending，重点应放在 syncer 的 watch/update 和租户 API 状态写权限；如果宿主根本没有物理 Pod，应检查同步开关、对象引用、admission、宿主 namespace quota 与 syncer 创建错误。若宿主 Pod 反复被删除重建，则先确认宿主控制器是否认为它不再属于某个 owner，或虚拟 Pod spec 是否持续改变。重启 syncer 只适合验证卡住的队列，不能代替对一次具体 create/update 失败原因的证据。

冲突诊断也要固定方向。先记录虚拟声明和宿主对象之间哪些字段不同：metadata 差异可能是双向行为；status 差异可能尚未回写；spec 差异可能表示 translator、admission 或外部控制器争抢。不要把“最终两端 YAML 不同”作为失败判据，因为 UID、namespace、name、node 信息和 vCluster 管理字段本来就允许不同。好的验收语句是“租户看见 Ready 且宿主物理 Pod Ready”“Service 能访问 Pod”“PVC 在宿主被 provision”以及“未启用对象仍只存在于预期 API”，而不是“对象 JSON 完全相等”。

## 动手实验

实验创建独立 kind 集群 `vc-syncer-02` 和 vCluster `tenant-b`。先固定 v0.38.0 CLI；如果机器不是 amd64，应改为官方发布中的匹配架构，而不是改 vCluster 版本。

{% raw %}
```bash
set -euo pipefail
command -v docker kind kubectl curl base64 >/dev/null
if kind get clusters | grep -qx 'vc-syncer-02'; then exit 1; fi
kind create cluster --name vc-syncer-02 --image kindest/node:v1.34.0 --wait 120s
mkdir -p "$HOME/.local/bin"
curl -fsSL -o "$HOME/.local/bin/vcluster" \
  https://github.com/loft-sh/vcluster/releases/download/v0.38.0/vcluster-linux-amd64
chmod +x "$HOME/.local/bin/vcluster"
export PATH="$HOME/.local/bin:$PATH"
vcluster create tenant-b --namespace tenant-b --connect=false
kubectl -n tenant-b wait --for=condition=Ready pod/tenant-b-0 --timeout=180s
vcluster connect tenant-b --namespace tenant-b --print > tenant-b.kubeconfig
```
{% endraw %}

在租户创建四类依赖：Deployment、Service、Secret、ConfigMap 和 PVC。配置经过虚拟 API 的 controller-manager 后才会产生 Pod。

{% raw %}
```yaml
# pipe this document directly to kubectl with --kubeconfig
apiVersion: v1
kind: ConfigMap
metadata: {name: app-config, namespace: default}
data: {GREETING: hello-from-tenant}
---
apiVersion: v1
kind: Secret
metadata: {name: app-secret, namespace: default}
stringData: {TOKEN: demo-value}
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: app-data, namespace: default}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 100Mi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, namespace: default}
spec:
  replicas: 1
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        envFrom:
        - configMapRef: {name: app-config}
        - secretRef: {name: app-secret}
        volumeMounts:
        - {name: data, mountPath: /data}
      volumes:
      - name: data
        persistentVolumeClaim: {claimName: app-data}
---
apiVersion: v1
kind: Service
metadata: {name: web, namespace: default}
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 80}]
```
{% endraw %}

把上面的文档保存为 `syncer-lab.yaml` 后执行：

```bash
KUBECONFIG=tenant-b.kubeconfig kubectl apply -f syncer-lab.yaml
KUBECONFIG=tenant-b.kubeconfig kubectl rollout status deploy/web --timeout=120s
KUBECONFIG=tenant-b.kubeconfig kubectl get deployment,replicaset,pod,service,pvc
KUBECONFIG=tenant-b.kubeconfig kubectl get configmap app-config
KUBECONFIG=tenant-b.kubeconfig kubectl get secret app-secret
kubectl -n tenant-b get pod,service,endpoints,endpointslice,configmap,secret,pvc
kubectl -n tenant-b get deployment,replicaset
```

**预期结果**：租户有 `Deployment/web`、ReplicaSet、Pod、Service、PVC；宿主 `tenant-b` 只有改名后的物理 Pod/Service/Endpoint/EndpointSlice/按需 Secret/ConfigMap/PVC 等，没有 `Deployment/web` 或对应 ReplicaSet。Pod 若因 kind 环境的卷 provisioner 变化保持 Pending，仍应先确认宿主 PVC 已同步，再排查 StorageClass；本文不把某个本地 provisioner 绑定为 vCluster 行为。

再验证业务引用没有因为改名失效（probe Pod 也是 sync 对象），并只比较 Secret key，不打印 value：

```bash
KUBECONFIG=tenant-b.kubeconfig kubectl run probe --image=curlimages/curl:8.17.0 \
  --restart=Never --rm -i -- curl -fsS http://web.default.svc.cluster.local
KUBECONFIG=tenant-b.kubeconfig kubectl get secret app-secret \
  -o jsonpath='{.data.TOKEN}' | base64 -d | wc -c
HOST_POD=$(kubectl -n tenant-b get pod -o name | grep 'web-.*-x-default-x-tenant-b' | head -n1)
kubectl -n tenant-b annotate "$HOST_POD" lab.loft.sh/host-controller=observed --overwrite
KUBECONFIG=tenant-b.kubeconfig kubectl wait pod -l app=web \
  --for=jsonpath='{.metadata.annotations.lab\.loft\.sh/host-controller}'=observed --timeout=60s
```

**预期结果**：Service 返回 nginx 首页；Secret 长度大于 0；metadata annotation 从宿主物理 Pod 返回虚拟 Pod，证明 metadata 双向行为，但不代表 Pod spec 任意字段都双向。若 annotation 未回写，应查看 label/annotation patcher 和 vCluster 日志，而不是给宿主对象手工删除 ownerReference。

**清理**：先清 vCluster，再删除 kind；删除实验清单，不删除其他 kubeconfig。

```bash
rm -f syncer-lab.yaml tenant-b.kubeconfig
vcluster delete tenant-b --namespace tenant-b --ignore-not-found
kind delete cluster --name vc-syncer-02
```

## 常见误区与排障

- **误区：所有租户对象都会在宿主复制一份。** 排障：先分清“同步器注册”“配置启用”“本次对象被引用”，再比较固定默认值。Deployment 不在资源 sync registry 中；Secret 还受 `all: false` 影响。
- **误区：同名 Pod 必然是同一对象。** 排障：同时记录两端 `apiServer`、namespace、name、UID 和管理 annotation；宿主名称包含 namespace/vCluster 编码，resourceVersion 只在各自 API 内有效。
- **误区：ConfigMap/Secret 引用只要复制对象就行。** 排障：验证 Pod volume/envFrom、ServiceAccount token、PVC claimName 与 Service selector 均已按映射处理；单独看到同名资源不代表引用可用。
- **误区：PV 没出现所以 PVC 同步坏了。** 排障：默认 PV 同步关闭；先确认宿主 PVC、StorageClass 和 CSI 状态。不同层的 Pending 原因不能互相替代。
- **误区：宿主手工改物理 Pod 能永久修复租户。** 排障：检查注解与 managedFields；syncer 可能只接受元数据或状态字段并恢复其他字段。修改声明源，而不是绕过 vCluster 管理 marker。
- **误区：`auto` 等于 enabled。** 排障：打印最终 vCluster 配置、API discovery 和节点/CSI 条件；auto 是运行时条件，不是固定真值。

## 自测题

<details markdown="1">
<summary>自测 1：为什么宿主没有 Deployment/ReplicaSet，Pod 还能运行？</summary>

租户控制面先完成 Deployment 到 ReplicaSet、Pod 的调谐；只把需要宿主调度和执行的 Pod 同步。Deployment 的控制循环在租户 API，宿主 scheduler/kubelet 负责物理 Pod。
</details>

<details markdown="1">
<summary>自测 2：v0.38.0 默认启用到宿主的固定开关有哪些？</summary>

`pods`、`services`、`endpoints`、`endpointSlices`、`persistentVolumeClaims`、`configMaps`、`secrets`。最后两类默认 `all: false`，fromHost 默认还启用 `events`。
</details>

<details markdown="1">
<summary>自测 3：为什么宿主 Pod annotation 可能回到租户而 selector 不会？</summary>

labels/annotations 的双向语义与 Pod status 等白名单字段不同；selector、名称、ownerReference 等受身份和调度转换规则约束。双向同步必须逐资源、逐字段验证。
</details>

<details markdown="1">
<summary>自测 4：看到 fromHost StorageClass 为 auto 时怎么判断？</summary>

检查最终渲染配置、宿主 discovery、能力与相关 syncer 日志；不能把 `auto` 直接改写成 true 或 false。更不能据此假设租户可创建或修改宿主 StorageClass。
</details>

## 延伸阅读与参考资料

- [vCluster v0.38：Resource synchronization](https://www.vcluster.com/docs/vcluster/0.38.0/configure/sync)
- [vCluster v0.38：Pod creation](https://www.vcluster.com/docs/vcluster/0.38.0/overview/resource-synchronization/pod-creation)
- [vCluster v0.38：Storage](https://www.vcluster.com/docs/vcluster/0.38.0/overview/storage)
- [vCluster v0.38.0 固定配置：config/values.yaml](https://github.com/loft-sh/vcluster/blob/v0.38.0/config/values.yaml)
- [vCluster v0.38.0 固定源码：syncer 注册器](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/register.go)
- [vCluster v0.38.0 固定源码：单 namespace 映射](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/util/translate/single_namespace.go)
- [vCluster v0.38.0 固定源码：Pod translator](https://github.com/loft-sh/vcluster/blob/v0.38.0/pkg/controllers/resources/pods/translate.go)
- [vCluster v0.38.1 官方标签](https://github.com/loft-sh/vcluster/tree/v0.38.1)

## 下一篇预告

下一篇继续深入控制面：拆开虚拟 controller-manager、scheduler、CoreDNS 与 kube-proxy/网络模型，验证“声明在租户、解析与执行在不同边界”时，控制器状态、DNS 和连接失败应在哪一层观察。
