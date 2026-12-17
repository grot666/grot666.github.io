---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第1篇：声明式 API 与 reconcile 循环"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "reconcile"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 1
description: "理解期望状态与实际状态的差异，以及 level-triggered reconcile 循环为何必须幂等。"
---

## 学习目标

- 能用自己的话解释 desired state 与 observed state 的区别。
- 能说清为什么 Kubernetes 控制器是 level-triggered 而非 edge-triggered。
- 能解释控制器为什么必须幂等，以及不幂等会导致什么问题。
- 能在 kind 集群中通过删除 Pod 和修改副本数观察 Deployment/ReplicaSet 的 reconcile 行为。

## 前置知识

你已经在[Learning Notes on Kubernetes](/2024/01/09/k8s/) 里接触过 Pod、Deployment 的基本概念。本篇不重复这些概念，而是把它们放到“控制器如何工作”的视角下重新理解。

## 引子

你用 `kubectl scale deployment myapp --replicas=3` 把副本数改成 3，然后手动 `kubectl delete pod` 删掉其中一个 Pod。几秒后又出现了一个新的 Pod。这个行为你很熟悉，但它背后发生了什么？

如果你认为“Deployment 监听了一个删除事件，然后创建了新 Pod”，那么下一个问题是：如果控制器正好没看到这个事件呢？如果 API Server 重启了呢？如果控制器自己重启了呢？

这就是声明式 API 要解决的核心问题。

## 正文

### 期望状态与实际状态

Kubernetes 中大部分资源都有两个重要字段：

- `spec`：你声明的期望状态（desired state）。
- `status`：控制器观察到的实际状态（observed state）。

你不直接告诉系统“去做什么”，而是告诉它“我希望世界变成什么样”。控制器的工作就是不断观察实际状态，如果和期望不一致，就执行动作让它们趋于一致。这个过程叫 **reconcile**（调和、靠拢）。

一个简单的直觉模型：你把温度计设成 22°C（spec），控制器不断读取当前温度（status），如果偏低就打开加热，偏高就打开制冷。它不关心“谁把温度改了”，只关心“现在是不是 22°C”。

### level-triggered 与 edge-triggered

事件驱动（edge-triggered）的系统会说：“当发生删除 Pod 事件时，创建一个新 Pod。”这种方式对丢事件非常敏感——一旦没看到事件，系统就不知道该做什么。

Kubernetes 控制器是 **level-triggered**：它只看当前的状态。当前有几个 Pod？期望有几个？不管之前发生过什么，只要差异存在，就继续执行动作直到一致。

这带来两个重要性质：

1. **容错**：控制器重启、网络闪断、API Server 瞬时不可用，都不会导致状态永久偏离。重启后它只要再看一眼当前状态就能继续工作。
2. **幂等要求**：同一个状态可能被处理多次。如果控制器的动作不幂等，就会出问题。

### 为什么必须幂等

假设你写一个控制器，每次发现 Pod 数量不足就“创建一个新 Pod”。如果 reconcile 被触发了两次（比如因为缓存刷新或重启），它就会创建两个 Pod。这就是不幂等。

正确的做法是：计算“当前有几个，期望有几个，差多少”，然后只创建缺少的那部分。即使被调用多次，结果也是一样的。

Deployment 控制器不直接管 Pod，它管 ReplicaSet；ReplicaSet 控制器再管 Pod。这些控制器都是 level-triggered 且幂等的。

## 动手实验

实验环境：WSL2 + kind（或 k3d）。以下命令在 WSL 的 bash 中执行。

### 准备

```bash
kind create cluster --name controller-demo
kubectl get nodes
```

### 实验 1：删除 Pod 观察补回

```bash
kubectl create deployment nginx --image=nginx:1.27 --replicas=2
kubectl get pods -l app=nginx -w
```

另开一个终端，删掉一个 Pod：

```bash
POD=$(kubectl get pod -l app=nginx -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod $POD
```

观察：旧 Pod 进入 Terminating，几秒后出现新 Pod，最终仍是 2 个 Running。

### 实验 2：手动改副本数

```bash
kubectl scale deployment nginx --replicas=3
kubectl get rs,pods -l app=nginx
```

修改 Deployment 的 spec.replicas 为 1（会被控制器改回？不会，因为你改的是 desired state）：

```bash
kubectl patch deployment nginx --type=json -p='[{"op":"replace","path":"/spec/replicas","value":1}]'
kubectl get deployment nginx
```

副本数会稳定在 1。如果你想让控制器把它改回，需要再次 scale 到 3。

### 清理

```bash
kind delete cluster --name controller-demo
```

## 常见误区与排障

| 现象 | 原因 | 处理 |
|------|------|------|
| 删除 Pod 后不补回 | 没有控制器管理（直接创建的 Pod）或控制器未运行 | 检查是否有 ownerReferences；检查 controller 日志 |
| 修改 spec 后没有反应 | 控制器未监听该资源，或 reconcile 失败 | `kubectl describe` 看 events；看控制器日志 |
| 副本数一直在变动 | 控制器不幂等或多个控制器冲突 | 检查是否有多个控制器在管理同一资源 |

## 自测题

1. 为什么说 Kubernetes 控制器是 level-triggered？
2. 如果控制器在处理过程中崩溃，重启后会发生什么？
3. 为什么“每次发现不足就创建一个 Pod”这种写法不幂等？

<details markdown="1"><summary>答案</summary>

1. 因为它只根据当前 observed state 与 desired state 的差异做决策，而不是根据历史事件。
2. 重启后会重新读取当前状态并继续 reconcile，不会因为“没看到之前的事件”而停止工作。
3. 因为同一个差异状态可能触发多次 reconcile，导致创建超出期望数量的 Pod。

</details>

## 延伸阅读与参考资料

- [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Declarative Management of Kubernetes Objects](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/)
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

## 下一篇预告

下一篇我们会打开一个 Kubernetes 对象，看看它的全部字段，以及控制器是如何通过 list/watch “看见”变化的。
