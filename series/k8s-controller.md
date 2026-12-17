---
layout: default
title: Kubernetes 控制器模式与声明式 API
series: k8s-controller
series_title: Kubernetes 控制器模式与声明式 API
---

# Kubernetes 控制器模式与声明式 API

本系列从声明式 API 的心智模型开始，逐步深入 reconcile 循环、CRD、conditions、finalizer、Server-Side Apply 与 RBAC，为后续 Argo CD 原理打下基础。

## 学习路径

1. 声明式 API 与 reconcile 循环
2. API Server 的对象模型与 list/watch
3. CRD：自定义 API 的定义方式
4. 状态回写：generation、observedGeneration 与 conditions
5. ownerReferences、finalizer 与删除
6. Server-Side Apply 与 field manager
7. 身份、RBAC 与准入控制
8. 综合实战：最小控制器与一个“可观察”的 CR

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "k8s-controller" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 已覆盖概念与术语表

（随文章发布逐步更新）

- **desired state / observed state**：期望状态与实际状态。
- **reconcile**：控制器将实际状态向期望状态靠拢的过程。
- **level-triggered**：基于当前状态而非事件边沿触发的调度模式。
