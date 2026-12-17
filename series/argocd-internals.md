---
layout: default
title: Argo CD 从会用到懂原理
series: argocd-internals
series_title: Argo CD 从会用到懂原理
---

# Argo CD 从会用到懂原理

本系列从架构全景开始，深入集群连接、AppProject、repo-server 渲染、controller 缓存与 tracking、同步机制与 Health，最终讨论多实例共存。

## 学习路径

1. 架构全景：一次提交如何到达集群
2. 连接集群：cluster Secret 与 TLS 校验
3. AppProject、RBAC 与 API 权限
4. repo-server：清单如何生成
5. controller 的集群缓存、diff 与 tracking
6. 同步机制：.operation、选项与重试
7. Health 与状态读取
8. 综合实战：多个 Argo CD 实例能否共存

## 文章列表

<ul>
{% assign series_posts = site.posts | where: "series", "argocd-internals" | sort: "series_order" %}
{% for post in series_posts %}
  <li><a href="{{ post.url }}">{{ post.series_order }}. {{ post.title }}</a></li>
{% endfor %}
</ul>

## 已覆盖概念与术语表

（随文章发布逐步更新）
