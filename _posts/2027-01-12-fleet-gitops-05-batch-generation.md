---
layout: post
title: "集群舰队 GitOps · 第5篇：ApplicationSet 批量生成的安全边界"
date: 2027-01-12
author: yucheng YAN
tags: ["fleet-gitops", "Argo CD", "ApplicationSet", "GitOps", "Kind"]
series: "fleet-gitops"
series_title: "集群舰队 GitOps"
series_order: 5
description: "从 generator 基数、稳定名称、删除语义到灰度波次，把 ApplicationSet 变更控制在可审计、可回滚、低爆炸半径的范围内。"
---

## 学习目标

- 分辨 Cluster、Git generator 与 ApplicationSet、application-controller 的职责。
- 设计稳定且唯一的 Application 名称，提前发现基数和所有权冲突。
- 正确组合 `preserveResourcesOnDeletion`、ownerReference、finalizer 与非级联删除。
- 用 rollout wave、canary、diff、审计和反向删除建立低风险发布路径。

## 前置知识

本文以 Argo CD v3.5.x 为基线，实验 Kubernetes 为 1.36–1.37。读者应理解 `Application`、AppProject、Git desired state 和目标集群 live state。示例只生成 Application，不自动同步业务负载；生产仓库中的 `project`、destination 和资源范围仍须通过独立治理约束。

## 引子

ApplicationSet 最危险的能力不是“多”，而是“由少量输入控制大量对象”。给一个 Cluster Secret 加标签，可能同时生成新 Application；移动一个 Git 目录，可能删除旧对象；改动名称模板，可能制造看似迁移、实则删除重建的整波变化。安全发布的单位不是 YAML 文件，而是一次生成集合变化的完整影响面。

## 正文

### 先画出生成链，再限制输入

Cluster generator 从 Argo CD 命名空间中的 cluster Secret 读取 `name`、`server`、`project` 以及标签和注解。Git directory generator 从目录结构产生路径参数，Git file generator 从匹配文件中的内容产生参数；Matrix 或 Merge 只会进一步组合这些输入。generator 产出参数集，template 渲染 `Application`，ApplicationSet controller 对账子对象；repo-server 和 application-controller 才负责渲染、比较与同步。

因此应把 generator 输入视为受控接口。Cluster generator 不要裸用所有集群，应以明确标签选择实验或环境分组。Git generator 的路径和 JSON/YAML 文件必须控制写入者，尤其不能让普通贡献者随意模板化 AppProject：该输入若能选到高权限项目，影响面会超出“多部署一个目录”。开启 Go template 时固定 `missingkey=error`，让缺字段失败，而不是用空字符串悄悄生成其他目标。

发布前先比较旧、新参数集合，而不只是比较模板文本。逐项统计将创建、更新、删除多少个 Application，哪个 cluster Secret、目录或文件触发变化。对单次删除数量、跨环境数量和目标切换设置人工门槛。外部源暂时返回空集合时，不应自动解释为“应该删除全部”；先区分请求失败、空数据和有意删除，再允许 reconcile。

### 名称必须稳定、唯一、可追溯

`metadata.name` 是生成对象的核心身份。优先使用 Cluster generator 提供的 `nameNormalized`，或 Git 参数的 `basenameNormalized`，再组合有限、固定顺序的环境和组件字段；不要把任意描述、可变分支名或完整服务器地址直接放进名称。Kubernetes 名称既有语法约束，也有长度上限。仅做小写替换并不足够；长组合还需要定义截断规则和稳定指纹，且同一规则应在控制面验证中测试。

名称唯一性应跨生成器组合验证，而不是等到 API 冲突才发现。两个参数集合若渲染成同名 Application，它们会竞争同一个真实对象，更新来源不再可审计。模板还应写入机器可读标签，例如环境、区域、所有者和 rollout wave，但标签只用于筛选和观测，不替代 Application 名称。Git revision 使用固定提交或受保护 tag，至少在审计与回滚记录中保存 resolved revision。

### 删除语义必须拆成三段

删除 ApplicationSet、删除 Application、删除集群资源是三件不同的事。子 Application 通常有指向父对象的 ownerReference；默认还有 Argo CD 资源 finalizer。`preserveResourcesOnDeletion: true` 会让生成的 Application 不带该资源 finalizer，因此删除 Application 时保留已部署资源；它既不会阻止 ownerReference 删除 Application，也不是暂停按钮。

| 操作 | Application | 工作负载资源 |
|---|---|---|
| 删除父对象，默认策略 | 级联删除 | 通常继续删除 |
| 删除父对象，`preserve=true` | 级联删除 | 通过缺少资源 finalizer 保留 |
| `--cascade=orphan`，默认策略 | 保留 | 以后删除 Application 时仍会删除 |
| orphan + `preserve=true` | 保留 | 以后删除 Application 时也保留 |

因此撤销一个生成器结果前，先记录 ownerReference、finalizer、tracking 标识和目标 namespace；发布计划要说明“是否只移走目录记录”“是否保留运行中资源”。`applicationsSync: create-only` 或 `create-update` 能限制生成器对删除的主动对账，但不能替代 Kubernetes ownerReference：删除父 ApplicationSet 仍可能触发级联。真正的删除保护需要同时设计父子生命周期与 Application finalizer。

### 波次不是一次性调大并发

v3.5.x 的 Progressive Syncs 是 beta 功能。`RollingSync` 按生成 Application 的标签逐步更新；每一组必须进入 Healthy，才进入下一组。`maxUpdate: 1` 或较小批量可把一个环境当作 canary，但“1”只是示例约束，不是通用容量公式。未匹配任何 step 的 Application 不会被该策略同步，必须显式处理。

建议把波次定义为 canary、有限区域、其余同故障域，再定义推进门槛：只观察目标 Application 的 Healthy/Sync，并同时检查业务探针、错误率和依赖变化。canary 失败就冻结下一步，修正模板后重新从该波验证；不要以手工跳过 unhealthy 批次掩盖失败。`deletionOrder: Reverse` 用于与波次相反的删除顺序，例如先拆可选前端，再拆依赖。反向删除只改变顺序，不能替代依赖关系审查。

### dry-run、diff、审计与回滚

变更至少经过三层检查：CLI 本地 `generate` 或等价渲染，确认参数与名称；`kubectl apply --dry-run=server -f`，确认 CRD/schema 和准入；在不自动同步的 Application 上执行 `argocd app diff`，确认 live 与 desired。ApplicationSet controller 的 `--dryrun` 是只读模式，适合观察整个 reconcile 而不写子对象；它不是 `kubectl` 的 API dry-run。两者用途不同，不能互相替代。

审计包应保存旧/新 ApplicationSet、生成集合 diff、resolved Git revision、目标集群列表、预估增删、执行人和每波时间。回滚不是简单还原模板：若名称已改变，先判断旧 Application 会否恢复、新 Application 是否会被删除；若资源已同步，是否需迁移 tracking ownership。安全做法是先停止推进、撤销生成器集合变化，在隔离集群验证恢复结果，再恢复其他波次。

## 动手实验

### 低爆炸半径实验：三个 kind 集群、零自动同步

控制集群运行 Argo CD，两个独立目标集群只建立实验 namespace。生产示例必须改用自己批准的固定镜像、仓库和版本摘要。

```bash
kind create cluster --name fleet-hub
kind create cluster --name fleet-canary
kind create cluster --name fleet-stable
kubectl config use-context kind-fleet-hub
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.0/manifests/install.yaml
kubectl wait -n argocd deployment/argocd-server --for=condition=Available --timeout=300s
argocd cluster add kind-fleet-canary --name fleet-canary --yes --label fleet-lab=enabled --label fleet-phase=canary
argocd cluster add kind-fleet-stable --name fleet-stable --yes --label fleet-lab=enabled --label fleet-phase=stable
for c in canary stable; do
  kubectl --context kind-fleet-$c create namespace fleet-demo
  kubectl --context kind-fleet-$c label namespace fleet-demo blast-radius=lab
 done
```

创建以下集合时，先用 API dry-run；应用只被生成，不含自动同步，且保留删除资源语义：

{% raw %}
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: {name: fleet-batch, namespace: argocd}
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
  - clusters:
      selector:
        matchLabels: {fleet-lab: enabled}
  syncPolicy:
    applicationsSync: create-only
    preserveResourcesOnDeletion: true
  template:
    metadata:
      name: 'fleet-demo-{{.nameNormalized}}'
      labels: {fleet-phase: '{{index .metadata.labels "fleet-phase"}}'}
    spec:
      project: default
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps.git
        targetRevision: f58c7ed8cfe28ad70701c5923fdbd0154388ea9f
        path: guestbook
      destination: {server: '{{.server}}', namespace: fleet-demo}
```
{% endraw %}

```bash
kubectl apply --dry-run=server -f fleet-batch.yaml
kubectl apply -f fleet-batch.yaml
kubectl -n argocd get applications -l argocd.argoproj.io/application-set-name=fleet-batch
argocd app diff fleet-demo-fleet-canary
argocd app diff fleet-demo-fleet-stable
kubectl -n argocd get applicationset fleet-batch -o yaml | grep -E 'ownerReferences|finalizers|preserveResourcesOnDeletion'
```

若要验证波次，先只启用一个 canary Application 的手工同步；观察到健康后，再把标签波次扩到第二集群。不要在这个实验中删除 `fleet-batch` 前忽略资源 finalizer状态。清理时先删除 ApplicationSet，再分别删除 kind 集群；低爆炸半径来自“仅实验 namespace、无自动 sync、固定源、两个独立目标”，而不是来自 kind 本身。

## 常见误区与排障

- **名称冲突**：生成集合已有重复 name；先比较参数集，不要只看 Helm/Kustomize 输出。
- **目录删除后资源还在**：检查 `applicationsSync`、Application ownerReference、资源 finalizer和 `preserveResourcesOnDeletion`。
- **波次停住**：RollingSync 等待被选 Application 健康；也检查未匹配 step 的应用与 sync window。
- **diff 为空但不放心**：diff 只表示本次 desired/live 结果，不证明 generator 再变动时不会改变目标。
- **dry-run 无变化**：分清 ApplicationSet controller 全局 `--dryrun` 与 API `--dry-run=server`。

## 自测题

<details markdown="1"><summary>1. `--cascade=orphan` 是否自动保留工作负载？</summary>
答案：不一定。它只保留 Application；若资源 finalizer 仍在，之后删除 Application 仍可能删除资源。</details>

<details markdown="1"><summary>2. 名称为什么不能只由目录 basename 组成？</summary>
答案：basename 在多个环境或矩阵路径间可能重复，且可能不合法或过长；还需稳定唯一规则与校验。</details>

<details markdown="1"><summary>3. RollingSync 能直接编排任意业务依赖吗？</summary>
答案：不能。它等待 Application 健康并按标签波次推进，复杂业务探针与依赖门禁仍需另行设计。</details>

## 延伸阅读与参考资料

以下链接固定到 Argo CD v3.5.0，不引用浮动分支：

- [Cluster generator](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Generators-Cluster.md)
- [Git generator 与模板化 Project 风险](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Generators-Git.md)
- [控制 Application 修改与 dry-run](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Controlling-Resource-Modification.md)
- [Application 删除与资源保留](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Application-Deletion.md)
- [Progressive Syncs 与 Reverse deletion](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Progressive-Syncs.md)
- [模板变量规范](https://github.com/argoproj/argo-cd/blob/v3.5.0/docs/operator-manual/applicationset/Template.md)

## 下一篇预告

下一篇不再增加 Application 数量，而是拆解控制器分片、缓存、repo-server、队列和 Kubernetes API 限速，识别真正的饱和点与故障域。