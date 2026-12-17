---
layout: post
title: "Kubernetes 控制器模式与声明式 API · 第8篇：一个最小控制器"
date: 2026-12-18
author: yucheng YAN
tags: ["k8s-controller", "Kubernetes", "controller-runtime"]
series: "k8s-controller"
series_title: "Kubernetes 控制器模式与声明式 API"
series_order: 8
description: "把前七篇收成一个进程：读 spec.color，写 status、条件和 observedGeneration，删除时先摘掉自己的 finalizer。不生成 kubebuilder 工程。"
---

## 学习目标

- 能对着 controller-runtime v0.25.3 的 `Reconcile` 说明：入参只有名字，没有事件类型。
- 能把一份 `HealthCheck` 调到 `status.color` 等于 `spec.color`，并且 `status.observedGeneration` 等于 `metadata.generation`。
- 能说明 `lastTransitionTime` 为什么在条件仍是 True 时不该被刷新。
- 能在删除对象时看到 finalizer 挡住删除，控制器摘掉之后对象才消失。
- 能指出这份 CRD 留给后续 Lua health 使用的字段是 `status.conditions`。

## 前置知识

前七篇分别写了 reconcile、对象与 watch、CRD、条件、finalizer、字段所有权、身份和准入。这一篇不再引入新的 API 概念，只把它们放进同一个进程。实验用 kind。Go 版本跟 [controller-runtime v0.25.3 的 go.mod](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/go.mod) 走，那一行是 `go 1.26.0`，依赖的 `k8s.io/*` 是 `v0.37.0`。比这个旧的 Go 不必硬编。

## 引子

到这里很容易再写一份“控制器原理”的提纲。kind 里真正缺的是一个你能停掉的进程：停掉之后改 `spec.color`，status 停在旧值；跑起来之后自己追上。下面这份程序只做这一件事，外加删除时摘掉 finalizer。它不用 kubebuilder 生成脚手架。生成器会把同一套逻辑拆进 api、config 和 main。本篇要看的是 `Reconcile` 函数本身。

## 正文

### 请求里没有事件类型

[v0.25.3 的 reconcile.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/reconcile/reconcile.go) 把 `Request` 定义成名字和命名空间。注释写明：调和是 level-based。动作不由单次事件驱动，而由从 API Server 或本地缓存读到的集群现状驱动。举例是 Pod 删除：请求里不会写着“有个 Pod 被删了”，函数要自己读，发现 Pod 不在了。

同一文件里的 `Reconcile` 约定：返回的 error 非空时，Result 被忽略，请求按指数退避重新入队。唯一的例外是 `TerminalError`，那一种不再重试。error 为空且 `RequeueAfter` 大于 0 时，到点再入队。本篇的成功路径返回空 Result 和 nil，不再轮询。下一次进入函数，是因为 watch 又把同一个名字放进了队列。队列会把相同的请求合并掉。

`client.IgnoreNotFound` 在 [interfaces.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/client/interfaces.go)：NotFound 变成 nil，其他错误原样返回。对象已经删掉时，调和应当结束，而不是退避重试。

这些句子里没有 “edge-triggered” 这个词。第 1 篇说过，官方控制器文档描述的是循环去对齐，level-based 这个词出现在这份库的注释里。两边说的是同一件事。

### 为什么不用生成出来的 Go 类型

kubebuilder 会为 CRD 生成结构体，再交给 `For(&yourv1.HealthCheck{})`。本篇用 `unstructured.Unstructured`，是为了把 CRD 的 YAML 和控制器放在一起读，而不先学代码生成。

这能工作，是因为 [apimachinery v0.37.0 的 Scheme.ObjectKinds](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/runtime/scheme.go) 对 `Unstructured` 有特例：对象自己声明的 GVK 就是它的 GVK，Kind 或 Version 为空则报错。controller-runtime 的 `For` 会调用 `GVKForObject`。所以 `SetGroupVersionKind` 必须发生在 `For` 和 `Get` 之前。空的 Unstructured 交给 `For`，控制器在启动时就会因为没有 Kind 失败。

不要用这一版里的 `ObjectReconciler` 配 Unstructured。那个适配器会 `reflect.New` 出一个新对象再 `Get`。新对象上没有你设置的 GVK。本篇自己写 `Reconcile(ctx, req)`，在函数里构造对象并设置 GVK。

整数用 [NestedInt64](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/apis/meta/v1/unstructured/helpers.go)。它只接受 `int64`，类型不对会把实际类型写进错误。通过 client 读回来的整数字段在这条路径上是 int64。若你改用 `encoding/json` 把对象解进 `map[string]interface{}`，数字会变成 float64，这个函数就会报错。那是另一条解码路径，不是本篇的 `r.Get`。

### 四个分支，每次都读全量

函数不做 “这是 update 事件所以只改 status”。每次都是：

1. `Get`。NotFound 就结束。
2. 已有 `deletionTimestamp`：只从 finalizer 列表里去掉 `healthchecks.demo.example.com/cleanup`，然后 `Update`。不写 status。外部没有要清理的资源，摘掉 finalizer 就是清理。
3. 没有这个 finalizer：补上，`Update`，返回。metadata 变更会再次入队，下一轮再写 status。
4. 比较 `spec.color` 和 `status.color`，以及 `status.observedGeneration` 和 `metadata.generation`。都相等就返回，避免空转。不相等才写 status 子资源。

条件 `Ready` 的 `status` 在本篇里一旦写成 True 就保持 True。`lastTransitionTime` 只在原来不是 True 时取现在。颜色从 blue 改成 red 时，条件状态没变，时间戳必须沿用旧值，变的是 `observedGeneration` 和 `status.color`。这是第 4 篇那条规则在代码里的样子。

status 用 `Status().Update` 写子资源，而不是 `Update` 整份对象。第 3 篇的 CRD 开了 status 子资源之后，这条调用才有独立端点。schema 里没有的字段会被裁掉，所以 `observedGeneration` 和 `conditions` 都写进 OpenAPI。

本篇的进程用你的 kubeconfig，kind 上通常是管理员。第 7 篇的只读实验如果还留在集群里，不要用那个 token 跑控制器，它写不了 status。生产里再换成专用 ServiceAccount：对 `healthchecks` 做 get、list、watch，对 `healthchecks/status` 做 update 和 patch。这里不把 Role 再搭一遍。

```mermaid
flowchart TD
  A[队列里只有名字] --> B[Get 当前对象]
  B -->|NotFound| C[结束]
  B -->|有 deletionTimestamp| D[摘掉 finalizer 并 Update]
  B -->|没有 finalizer| E[加上 finalizer 并 Update]
  B -->|spec 已反映到 status| F[返回空 Result]
  B -->|还没对齐| G[Status Update：color、Ready、observedGeneration]
```

### 这份代码故意不做什么

它不创建 Pod，也不写 ownerReferences。第 5 篇已经做过归属和级联。HealthCheck 没有子对象，删除时没有要等的级联，finalizer 只是为了让你看见“进程停了，删除会停住”。

它不用 Server-Side Apply。管理员 kubeconfig 下，对 status 子资源的 `Update` 足够把实验做完。第 6 篇的 field manager 留在 ConfigMap 那一课。若第二个进程也在写同一份 status，这里会得到冲突错误并返回。按 reconcile.go 的约定，非空 error 会退避重试。那是正确的失败。第一版不要把强制覆盖写进成功路径。

它不设置 `RequeueAfter`。`spec.color` 不会在集群外面自己变。spec 一改，watch 会把名字再放进队列。用固定间隔轮询，只会掩盖比较条件写错：明明已经对齐，却仍在刷 status。

`Named("healthcheck")` 不是功能开关。v0.25.3 的 builder 在你不调用 `Named`、但又能解析出 GVK 时，用 Kind 的小写当控制器名。`HealthCheck` 一样会变成 `healthcheck`。写出来，只是让日志里的名字不依赖这条回退。

实验若看到 `status.observedGeneration` 的类型错误，先确认走的是 `r.Get`，而不是自己 `json.Unmarshal` 进 `map[string]interface{}`。后者把整数解成 float64，`NestedInt64` 会拒绝，并在错误里写出实际类型。不要为了消掉这个错误去改 CRD 的 format。



### 这份 CRD 以后怎么被健康检查读

对象的契约就三样。`spec.color` 是人写的期望。`status.color` 是控制器确认过的值。`status.conditions` 里类型为 `Ready`、状态为 `True`，表示两边一致，并且 `observedGeneration` 应等于当时的 `metadata.generation`。系列二写 Lua health 时，直接读这个条件。条件缺失，或 `observedGeneration` 落后于 generation，都应当看成还没就绪，而不是沿用上一次的 Healthy。本篇不写 Lua，也不在 Argo CD 里注册这个资源。

## 动手实验

先看 Go 版本。`go version` 低于 1.26 就停。controller-runtime v0.25.3 的 go.mod 写的是 1.26.0。本文不提供安装包地址。

```bash
kind create cluster --name controller-demo 2>/dev/null || true
```

把 CRD 存成 `healthcheck-crd.yaml`。

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: healthchecks.demo.example.com
spec:
  group: demo.example.com
  scope: Namespaced
  names:
    kind: HealthCheck
    plural: healthchecks
    singular: healthcheck
  versions:
  - name: v1
    served: true
    storage: true
    subresources:
      status: {}
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            required: [color]
            properties:
              color:
                type: string
          status:
            type: object
            properties:
              color:
                type: string
              observedGeneration:
                type: integer
                format: int64
              conditions:
                type: array
                items:
                  type: object
                  required: [type, status, reason, lastTransitionTime]
                  properties:
                    type:
                      type: string
                    status:
                      type: string
                    reason:
                      type: string
                    message:
                      type: string
                    lastTransitionTime:
                      type: string
                      format: date-time
                    observedGeneration:
                      type: integer
                      format: int64
```

```bash
kubectl apply -f healthcheck-crd.yaml
kubectl wait --for=condition=Established crd/healthchecks.demo.example.com --timeout=60s
```

控制器存成 `main.go`。模块路径用 `example.com/healthcheck` 即可。

```go
package main

import (
	"context"
	"fmt"
	"os"
	"time"

	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime/schema"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/log/zap"
)

const finalizer = "healthchecks.demo.example.com/cleanup"

var gvk = schema.GroupVersionKind{
	Group:   "demo.example.com",
	Version: "v1",
	Kind:    "HealthCheck",
}

type Reconciler struct {
	client.Client
}

func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	log := ctrl.LoggerFrom(ctx)
	obj := &unstructured.Unstructured{}
	obj.SetGroupVersionKind(gvk)
	if err := r.Get(ctx, req.NamespacedName, obj); err != nil {
		return ctrl.Result{}, client.IgnoreNotFound(err)
	}

	if !obj.GetDeletionTimestamp().IsZero() {
		return r.removeFinalizer(ctx, obj)
	}
	if !hasFinalizer(obj) {
		obj.SetFinalizers(append(obj.GetFinalizers(), finalizer))
		if err := r.Update(ctx, obj); err != nil {
			return ctrl.Result{}, err
		}
		log.Info("finalizer added")
		return ctrl.Result{}, nil
	}

	specColor, _, err := unstructured.NestedString(obj.Object, "spec", "color")
	if err != nil {
		return ctrl.Result{}, err
	}
	statusColor, _, err := unstructured.NestedString(obj.Object, "status", "color")
	if err != nil {
		return ctrl.Result{}, err
	}
	obs, obsFound, err := unstructured.NestedInt64(obj.Object, "status", "observedGeneration")
	if err != nil {
		return ctrl.Result{}, fmt.Errorf("status.observedGeneration: %w", err)
	}
	gen := obj.GetGeneration()
	if statusColor == specColor && obsFound && obs == gen {
		return ctrl.Result{}, nil
	}

	last := time.Now().UTC().Format(time.RFC3339)
	conds, found, err := unstructured.NestedSlice(obj.Object, "status", "conditions")
	if err != nil {
		return ctrl.Result{}, err
	}
	if found {
		for _, c := range conds {
			m, ok := c.(map[string]interface{})
			if !ok || m["type"] != "Ready" || m["status"] != "True" {
				continue
			}
			if t, ok := m["lastTransitionTime"].(string); ok && t != "" {
				last = t
			}
		}
	}

	status := map[string]interface{}{
		"observedGeneration": gen,
		"color":              specColor,
		"conditions": []interface{}{
			map[string]interface{}{
				"type":               "Ready",
				"status":             "True",
				"reason":             "ColorObserved",
				"message":            "status.color matches spec.color",
				"lastTransitionTime": last,
				"observedGeneration": gen,
			},
		},
	}
	if err := unstructured.SetNestedField(obj.Object, status, "status"); err != nil {
		return ctrl.Result{}, err
	}
	if err := r.Status().Update(ctx, obj); err != nil {
		return ctrl.Result{}, err
	}
	log.Info("status updated", "color", specColor, "generation", gen)
	return ctrl.Result{}, nil
}

func hasFinalizer(obj *unstructured.Unstructured) bool {
	for _, f := range obj.GetFinalizers() {
		if f == finalizer {
			return true
		}
	}
	return false
}

func (r *Reconciler) removeFinalizer(ctx context.Context, obj *unstructured.Unstructured) (ctrl.Result, error) {
	kept := make([]string, 0, len(obj.GetFinalizers()))
	for _, f := range obj.GetFinalizers() {
		if f != finalizer {
			kept = append(kept, f)
		}
	}
	if len(kept) == len(obj.GetFinalizers()) {
		return ctrl.Result{}, nil
	}
	obj.SetFinalizers(kept)
	if err := r.Update(ctx, obj); err != nil {
		return ctrl.Result{}, err
	}
	ctrl.LoggerFrom(ctx).Info("finalizer removed")
	return ctrl.Result{}, nil
}

func main() {
	ctrl.SetLogger(zap.New())
	mgr, err := ctrl.NewManager(ctrl.GetConfigOrDie(), ctrl.Options{})
	if err != nil {
		panic(err)
	}
	sample := &unstructured.Unstructured{}
	sample.SetGroupVersionKind(gvk)
	err = ctrl.NewControllerManagedBy(mgr).
		For(sample).
		Named("healthcheck").
		Complete(&Reconciler{Client: mgr.GetClient()})
	if err != nil {
		panic(err)
	}
	if err := mgr.Start(ctrl.SetupSignalHandler()); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

```bash
mkdir -p healthcheck-controller && cd healthcheck-controller
go mod init example.com/healthcheck
# 把上面的 main.go 放在这个目录
go get sigs.k8s.io/controller-runtime@v0.25.3
go mod tidy
go run .
```

`go get` 会按 v0.25.3 的 go.mod 拉 `k8s.io/* v0.37.0`。不要改成 floating 的 `latest`。另开一个终端操作集群。

### 实验 1：停掉进程时，status 不该自己变

先不要运行 `go run`。创建对象：

```yaml
apiVersion: demo.example.com/v1
kind: HealthCheck
metadata:
  name: sample
spec:
  color: blue
```

```bash
kubectl apply -f sample.yaml
kubectl get healthcheck sample -o jsonpath='gen={.metadata.generation} color={.status.color}{"\n"}'
```

预期：generation 是 1，`status.color` 为空。没有控制器，声明不会自己变成现状。

### 实验 2：跑起来之后对齐

启动 `go run .`。日志里应出现 finalizer 被加上，以及 status 被更新。字面格式随 zap 变化，不要要求跟某次粘贴逐字相同。然后：

```bash
kubectl get healthcheck sample -o jsonpath='gen={.metadata.generation} obs={.status.observedGeneration} color={.status.color} ready={.status.conditions[0].status} reason={.status.conditions[0].reason} fin={.metadata.finalizers[0]}{"\n"}'
```

预期：`gen` 与 `obs` 相等，color 为 blue，ready 为 True，reason 为 ColorObserved，finalizer 为 `healthchecks.demo.example.com/cleanup`。把 `lastTransitionTime` 抄下来。

改期望值：

```bash
kubectl patch healthcheck sample --type=merge -p '{"spec":{"color":"red"}}'
```

再跑同一条 jsonpath。预期：generation 比刚才大 1，observedGeneration 追上新值，color 为 red，ready 仍为 True。`lastTransitionTime` 与抄下来的相同。若时间戳变了，说明条件状态被当成了一次新的转换，回到代码里看 Ready 是否一直是 True。

### 实验 3：没有进程，删除会停住

在控制器还在跑时执行删除，对象应当消失，因为进程会摘 finalizer。先把进程停掉（Ctrl-C），再创建一次，等它因为没有进程而带着 finalizer 留下来是做不到的——finalizer 是进程加上的。所以顺序是：

1. 保证 `go run .` 正在跑，对象上已经有 finalizer。
2. 停掉 `go run .`。
3. 再删除。

```bash
kubectl delete healthcheck sample --wait=true --timeout=20s
```

预期：命令超时，对象还在，`deletionTimestamp` 有值，finalizer 还在。这就是第 5 篇的现象，这次挡住删除的是你自己的进程，而不是 API Server 的演示字符串。

重新 `go run .`。预期：日志出现 finalizer removed，对象随后消失。不需要再敲一次 delete。

### 清理

停掉 `go run .`，然后：

```bash
kubectl delete healthcheck sample --ignore-not-found --wait=false
kubectl patch healthcheck sample --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]' --ignore-not-found || true
kubectl delete crd healthchecks.demo.example.com --ignore-not-found
```

若对象已随实验 3 消失，patch 会失败，可以忽略。不要在 finalizer 还被活着的控制器使用时手工摘掉。那会跳过清理。本篇没有外部资源，所以停进程之后再摘是安全的。

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| `go run` 立刻因 missing kind 退出 | `For` 拿到的 Unstructured 没有 GVK | 在 `For` 之前 `SetGroupVersionKind` |
| status 一直空，日志没有 status updated | 控制器没用这份 kubeconfig，或 CRD 还没 Established 就启动了 | 先 wait Established，再在能 `kubectl get` 的同一环境里 `go run` |
| 改 color 后 observedGeneration 不动 | 进程没在跑，或 `Status().Update` 在报错后你没看日志 | 错误非空会退避重试。先看日志里的 conflict 或 schema 错误 |
| lastTransitionTime 每次 patch 都变 | 每次都 `time.Now()`，没有沿用已经是 True 的条件 | 按本篇那样只在状态不是 True 时刷新 |
| 删除一直卡住 | 进程停了，finalizer 还在 | 这是预期。启动进程让它摘，或确认进程已死之后再手工摘 |
| 用第 7 篇的 reader 跑这个进程 | 那个账号不能写 status | 实验用管理员 kubeconfig。生产另写 ServiceAccount |

## 自测题

1. `Reconcile` 的 `Request` 里为什么看不到“这次是删除还是更新”？
2. 对象已从 API 删除时，为什么要 `IgnoreNotFound`，而不是把错误返回去？
3. 颜色从 blue 改成 red，Ready 一直是 True。`lastTransitionTime` 应该变吗？
4. 停掉进程再删除 `HealthCheck`，对象为什么还在？
5. 系列二的 Lua 健康检查应当读哪个字段，才不会把过期的 Ready 当成当前健康？

<details markdown="1"><summary>答案</summary>

1. v0.25.3 的注释写明调和是 level-based。请求只带名字和命名空间，工作队列还会合并相同请求。函数必须 `Get` 当前对象，自己判断 deletionTimestamp、spec 和 status。
2. `IgnoreNotFound` 把 NotFound 变成 nil。按同一文件的约定，非空 error 会指数退避重试。对象已经不在了，再试也读不到，应当结束。
3. 不应该。`lastTransitionTime` 记录的是条件状态的转换。True 没变成 False 或 Unknown，时间戳沿用。要变的是 `status.color` 和 `observedGeneration`。
4. 对象上还有 `healthchecks.demo.example.com/cleanup`。API Server 会等 finalizer 列表空了才真正删除。进程停了就没有人摘这个字符串。
5. 读 `status.conditions` 里 Ready 的状态，同时看 `status.observedGeneration` 是否等于 `metadata.generation`。只看到上一次的 True、generation 已经往前走了，就是第 4 篇说的过期条件。

</details>

## 延伸阅读与参考资料

- [controller-runtime v0.25.3 reconcile.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/reconcile/reconcile.go)：`Request` 只有名字；调和是 level-based；非空 error 会退避，`TerminalError` 除外。
- [controller-runtime v0.25.3 interfaces.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/client/interfaces.go)：`IgnoreNotFound` 只吞掉 NotFound。
- [controller-runtime v0.25.3 builder](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/builder/controller.go)：`For` 声明被调和的对象类型，并用该对象的 GVK 建立 watch。
- [controller-runtime v0.25.3 go.mod](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/go.mod)：`go 1.26.0`，`k8s.io/*` 为 `v0.37.0`。
- [apimachinery v0.37.0 scheme.go](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/runtime/scheme.go)：Unstructured 使用对象上已填写的 GVK。
- [apimachinery v0.37.0 unstructured helpers](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/apis/meta/v1/unstructured/helpers.go)：`NestedInt64` 只接受 int64。

## 下一篇预告

系列一到这里为止。系列二从 Argo CD 的组件写起。讲到 Lua 健康检查时，会回到本篇这个 `HealthCheck`：Ready 为 True 且 `observedGeneration` 追上 generation，才算健康。
