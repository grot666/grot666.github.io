---
layout: post
title: "vCluster 内部原理 · 第5篇：多租户隔离边界与资源争用"
date: 2027-01-06
author: yucheng YAN
tags: ["vcluster-internals", "vCluster", "Kubernetes", "multitenancy", "security"]
series: "vcluster-internals"
series_title: "vCluster 内部原理"
series_order: 5
description: "把 vCluster 的 API 隔离、共享节点、RBAC、Pod Security、同步资源与 SSA 冲突拆开，用可验证的威胁模型讨论多租户边界。"
---

## 学习目标

- 画出“租户 API”“宿主 API”“内核/节点”“控制器”四条信任边界，而不是笼统称为隔离。
- 识别 RBAC、capabilities、Pod Security、host namespace 与节点可见性的不同作用。
- 解释 CRD/控制器同步、多个 GitOps 或控制器写同一对象时的 SSA 所有权冲突。
- 用 quota、requests/limits、PriorityClass 和容量预留控制 noisy neighbor。
- 在一次性的 kind 集群里安全复现字段冲突与 Pod Security 拒绝。

## 前置知识

默认已理解前四篇的 API 转发、对象同步、名称改写和共享/私有节点模型。系列基线是 **vCluster v0.38.0**；截至 2026-12-18，官方 GitHub 的最新稳定 release 是 **v0.38.1**。本文逐项核对 v0.38.0 固定标签源码及 v0.38.1 release，未引用未发布分支。命令实验的 Kubernetes 版本为 1.36–1.38；所说“最新”仅表示核验日期，不是未来兼容承诺。

## 引子

租户调用自己的 API Server，只看得到自己的 Kubernetes 对象，容易产生“已经硬隔离”的错觉。共享节点时，真实 Pod、容器运行时和 Linux 内核仍属于宿主。vCluster 首先提供控制面与命名/API 隔离；它不会自动把共享内核变成虚拟机，也不会替代节点加固。反过来，把全部需求都降格为 namespace，又会失去独立 API、RBAC、CRD 版本和控制器生命周期。正确问题是：威胁主体能否提交任意工作负载，攻击面位于 API、网络、内核还是资源耗尽。

## 正文

### 隔离边界与最小威胁模型

对共享节点，至少记录五类主体：租户管理员、租户普通用户、同步器、宿主管理员和已被入侵的 Pod。租户管理员通常拥有自己的 API/RBAC，但不能直接读写宿主其他 namespace；共享节点上的 Pod 却仍共享宿主内核、节点网络、运行时、存储驱动和可被放大的设备接口。因而共享节点适合可约束的可信团队、开发、测试或 CI，不是面向不可信外部租户的默认安全边界。私有节点把机器分配给租户，降低跨租户内核和节点影响面，但仍需守护宿主控制面、存储与网络。

威胁模型应用“负面陈述”：例如 `privileged Pod 必须被拒绝`、`tenant A 不能读取 tenant B Secret`、`租户不能修改 Node`、`单租户耗尽 quota 后不能阻塞平台组件`。不要只写正面清单“可创建 Deployment”。每条负面陈述还要给验证入口：虚拟 API 的 `SelfSubjectAccessReview`、宿主 API 的对象观测、Pod Security admission、网络连通性和节点资源指标分别验证不同层。

### RBAC、capabilities、host namespace 与 Node

RBAC 只回答身份能否请求某 API 的某动词；它不会自动阻止 Pod 声明 `privileged`、`hostPID` 或危险 capability。Linux capability 是进程权限，Pod Security/准入策略检查 Pod 规约；二者不能互相替代。共享节点平台至少应拒绝未经审计的 `hostNetwork`、`hostPID`、`hostIPC`、主机路径挂载、特权容器和不受控 capability，推荐从 `restricted` PSS 开始，而不是只加 deny 字符串。

vCluster 可从宿主同步只读 Node 供租户观察或支持虚拟调度，但“看见 Node”绝不表示能写 Node。平台必须确认同步为只读，并在宿主 RBAC、sync 配置和租户 RBAC 上做交叉测试。租户若只需调度提示，可同步必要视图；若无需求，应不要暴露节点细节。Node 标签、taint、设备插件和拓扑扩展资源还可能泄露基础设施能力，应列入 API 数据最小化审查。

CRD 是另一条边界。租户控制面允许安装独立 CRD；CRD 只是 API/schema，真正动作还来自 webhook、controller 和宿主同步。若控制器运行在租户里，只能通过其凭据影响租户 API；若 CR 自定义同步器把部分字段带到宿主，则平台必须逐资源验证 group、scope、字段白名单和 controller 所需权限。KubeVirt、数据库 operator 等可由 CR 触发宿主 Pod、卷或特权行为，不能因为 CRD 被命名为普通自定义资源就信任它。默认只启用明确需要的 sync，不给通配同步。

还要区分“租户 API 对象存在”和“宿主控制器已处理”。例如，租户创建高权限工作负载时，虚拟 API 的 RBAC 可能允许，宿主 admission 仍能拒绝；同步器只负责映射，不能替代准入。排障应保留双方对象的 UID、名称、namespace 映射、resourceVersion 和失败事件，避免把宿主重写后的名字拿回租户查询。删除顺序也需要验证 finalizer：控制器未释放宿主资源时，租户对象删除卡住不一定是 API 故障。

平台凭据有三类独立边界。租户 kubeconfig 只用于租户 API；同步器 ServiceAccount 需要宿主限定 namespace 的读写权限；节点上的 controller、CSI 或 CNI 身份由宿主组件管理。不得把同步器凭据挂给租户 Pod，也不应让租户控制面 ServiceAccount 直接获得 `cluster-admin`。验证时可用 `kubectl auth can-i` 分别扮演三个身份，并对 Secret、Node、CRD、PodSecurity webhook 和 webhook configuration 做拒绝测试。

网络与 host namespace 也要做负面测试。NetworkPolicy 必须由底层 CNI 真正执行；策略对象成功创建只证明 API 接受。租户 Pod 若通过 hostNetwork 连接宿主网络、hostPID 观察宿主进程、hostPath 暴露宿主文件，容器外依赖会成为逃逸前提。平台应同时限制这些字段、监视可疑 socket/进程/设备，且仅把必要 Service 暴露给租户。DNS、外网出口、镜像仓库和元数据地址各自需要审计，不要用“同集群 Pod 可通信”作为唯一验证。

### 多个控制器、Argo CD 与 SSA 冲突

多个 Argo CD 实例只是常见可选例子；两个普通 controller、CI apply 和平台策略控制器也可能写同一宿主对象。名称、label 或各自的“同步成功”都不能证明归属。Server-Side Apply 将字段所有权记录在 `managedFields`：不同 field manager 修改不同字段可协作，二者以不同值声明同一字段时，第二次得到 409 Conflict。

治理方式是先画 field map：GitOps 管理副本数、镜像和 Pod template；HPA 管理 `spec.replicas`；策略控制器管理指定注解或容器安全字段。重叠字段必须只保留一个权威者，固定 manager 名称和 SSA 发送方。`--force-conflicts` 会转移所有权，不是常规解冲突开关；自动开启后控制器会持续争抢并掩盖设计错误。Argo CD 启用 SSA、另一个 Argo CD 或 operator 同时写宿主对象时，应使用不同目标、资源类型或明确所有权；prune 前还要核对 tracking identity，避免两个实例都声称删除同一资源。

调试顺序为：确认对象 UID 与所在 API（租户还是宿主）→ 查看 `managedFields` 中 manager、operation 与字段→ 对照实际控制器日志和 RBAC→ 决定交接字段，不先 force。字段被聚合为 atomic 时，即使 YAML 只改其中一项，也可能整块冲突；这属于 API schema 的合并语义，不是 vCluster 的偶发同步问题。

### 配额、优先级和 noisy neighbor

vCluster 的宿主 namespace ResourceQuota 可以约束同步后的 Pod、CPU、内存和对象数；它不是自动完成公平调度。没有 request 的 Pod 难以被可靠调度和记账，limit 也只约束容器运行时，不给其他租户预留峰值。因此应同时设置 vCluster policy quota、LimitRange、Pod requests/limits、磁盘/对象上限、节点池隔离和容量预留。

PriorityClass 只在需要调度而资源不足时影响抢占，也可能成为攻击面：不要让租户任意创建或选择跨平台高优先级。平台组件应使用明确、受宿主保护的 PriorityClass；租户级优先级应允许列表化并由 admission 限定。Quota 过度承诺时，所有租户总配额可超过实际容量，仍会按先到先得发生争用；不能把 quota 数字直接写成 SLO。API QPS、etcd 对象数、镜像拉取、网络带宽、卷 IOPS 同样是 noisy-neighbor 通道，要按真实瓶颈分别限流。

容量审查还应记录系统预留与驱逐顺序。只给平台 Pod 提高优先级，却让租户占满节点可分配磁盘或连接数，平台组件仍可能失败；只设置内存 quota，却不限制镜像层与空目录，也会留下临时存储竞争。建议为租户 tier 定义明确的 CPU/内存、Pod/对象、LoadBalancer、存储、API 并发和突发窗口，并用压测与故障注入证明超过阈值时可拒绝、可排队、可告警和可恢复。

## 动手实验

以下只创建 `vc-boundary-05`，实验不可指向生产。WSL 中先确认 Docker、kind、kubectl：

```bash
set -eu
command -v docker kind kubectl jq >/dev/null
kind get clusters | grep -qx vc-boundary-05 && {
  echo 'vc-boundary-05 已存在，拒绝覆盖'; exit 1;
}
kind create cluster --name vc-boundary-05 --wait 120s
kubectl create namespace boundary-lab
```

制造两个独立 SSA 流程。`controller-a` 先声明字段为 `blue`，模拟应用控制器；`argocd-a` 用不同值 `red` 模拟第二条声明流程：

```bash
cat > first.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata: {name: owner-demo, namespace: boundary-lab}
data: {color: blue}
EOF
cp first.yaml second.yaml
sed -i 's/color: blue/color: red/' second.yaml
kubectl apply --server-side --field-manager=controller-a -f first.yaml
if kubectl apply --server-side --field-manager=argocd-a -f second.yaml 2>conflict.log; then
  echo '实验失败：期望发生冲突'; exit 1
fi
grep -qi conflict conflict.log
kubectl -n boundary-lab get cm owner-demo -o json |
  jq '{color:.data.color, managers:[.metadata.managedFields[]?.manager]}'
```

预期 `color` 仍为 `blue`，拒绝是整次 Apply，不产生“部分写入”。下面只在实验对象上显式转移所有权，并观察 manager 变化：

```bash
kubectl apply --server-side --field-manager=argocd-a \
  --force-conflicts -f second.yaml
kubectl -n boundary-lab get cm owner-demo --show-managed-fields -o json |
  jq '{color:.data.color, owners:[.metadata.managedFields[]|{manager,operation,fieldsV1}]}'
```

再验证 Pod Security 在 Pod 创建入口，而非 RBAC 后生效：

```bash
kubectl label ns boundary-lab \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.36
cat > privileged.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata: {name: privileged, namespace: boundary-lab}
spec:
  containers:
  - name: test
    image: registry.k8s.io/pause:3.10
    securityContext: {privileged: true}
EOF
if kubectl apply --dry-run=server -f privileged.yaml >privileged.out 2>&1; then
  echo '实验失败：restricted 应拒绝 privileged'; exit 1;
fi
grep -E 'violates PodSecurity|privileged' privileged.out
kubectl auth can-i create clusterrole --as system:serviceaccount:boundary-lab:default
```

预期特权 Pod 被拒绝；default ServiceAccount 创建 ClusterRole 返回 `no`。前者证明 admission，后者证明 RBAC，二者不同。最后只删除整个实验集群：

```bash
kind delete cluster --name vc-boundary-05
rm -f first.yaml second.yaml conflict.log privileged.yaml privileged.out
```

## 常见误区与排障

| 现象 | 先验证 | 不应下的结论 |
|---|---|---|
| 租户看不到其他资源 | 同时测试租户凭据和宿主 namespace | API 视图隐藏不等于共享内核已隔离 |
| `restricted` 拒绝 Pod | 对照具体 PSS 字段、controller 生成模板 | 不要先关闭整个准入 |
| 节点内可见 Node | 读取是否只读、Node/Status 子资源权限 | 不能把 Node 视图等同 Node 管理权 |
| GitOps 报 409 | `managedFields`、manager、字段与 tracking id | 不要默认 `force-conflicts` |
| CRD 看起来可用 | controller 日志、同步 group/scope、宿主 RBAC | 不能只验证 `kubectl get crd` |
| 配额未满但延迟飙升 | CPU 节流、内存压力、网络/IO、QPS、调度事件 | quota 不是所有 noisy-neighbor 的答案 |

## 自测题

<details markdown="1">
<summary>1. 为什么租户 API 独立仍不足以承载不可信任租户？</summary>

共享节点仍共享内核、运行时、节点网络、存储与硬件；控制面隔离不消除这些攻击面。
</details>

<details markdown="1">
<summary>2. 同一 Deployment 由 HPA 和 GitOps 管理，最小设计原则是什么？</summary>

只让一个 manager 声明 replicas；HPA 通过自己的子系统调整，其它流程不能同时固定该字段。
</details>

<details markdown="1">
<summary>3. `force-conflicts` 后为什么下一次还可能冲突？</summary>

它把字段转交给当前 manager；旧 manager 若再次声明不同值，仍会冲突，归属争夺并未解决。
</details>

## 延伸阅读与参考资料

- [vCluster Security and tenant isolation](https://www.vcluster.com/docs/vcluster/overview/isolation.md)
- [vCluster Shared-node security hardening](https://www.vcluster.com/docs/vcluster/security/shared-nodes-hardening.md)
- [vCluster Pod security standard](https://www.vcluster.com/docs/vcluster/configure/policies/pod-security-standard.md)
- [vCluster Resource quota](https://www.vcluster.com/docs/vcluster/configure/policies/resource-quota.md)
- [vCluster sync from the control plane cluster](https://www.vcluster.com/docs/vcluster/configure/sync/from-host.md)
- [vCluster v0.38.0 `config/config.go`](https://github.com/loft-sh/vcluster/blob/v0.38.0/config/config.go)
- [vCluster v0.38.1 release](https://github.com/loft-sh/vcluster/releases/tag/v0.38.1)
- [Kubernetes Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Kubernetes Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Kubernetes Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [Kubernetes Pod Priority and Preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)

## 下一篇预告

下一篇把隔离机制提升为工程选择：何时用 namespace、vCluster 或独立集群，并补齐故障域、升级、备份、凭据轮换与灰度上线清单。
