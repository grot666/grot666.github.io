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

前七篇依次介绍了 reconcile、对象与 watch、CRD、conditions、finalizer、字段所有权、身份和准入。本文不再引入新的 API 概念，而是把这些内容放进同一个进程。实验使用 kind。Go 版本以 [controller-runtime v0.25.3 的 go.mod](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/go.mod) 为准，其中声明 `go 1.26.0`，依赖的 `k8s.io/*` 版本为 `v0.37.0`，无需强行使用更旧的 Go。

## 引子

讲到这里，再列一遍“控制器原理”并没有太多价值。真正适合用 kind 验证的是一个可以停下来的进程：停掉它以后修改 `spec.color`，status 会保持旧值；重新启动后，控制器会自动追上变化。下面的程序只做这件事，另外在删除时移除 finalizer。它不使用 kubebuilder 生成工程，而是直接聚焦 `Reconcile` 函数本身。

## 正文

### 请求里没有事件类型

[v0.25.3 的 reconcile.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/reconcile/reconcile.go) 只在 `Request` 中保存名称和命名空间。注释说明调和采用 level-based 模式：控制器依据从 API Server 或本地缓存读取到的当前状态行动，而不是依据某一次具体事件。以删除 Pod 为例，请求不会写明“刚才有 Pod 被删除”，函数需要自行读取并发现对象已经不存在。

同一文件还约定了 `Reconcile` 的返回语义：如果 error 非空，Result 会被忽略，请求按指数退避重新入队；`TerminalError` 是唯一例外，不会再重试。如果 error 为空且 `RequeueAfter` 大于 0，请求会在指定时间后重新入队。本文的成功路径直接返回空 Result 和 nil，不主动轮询；后续调用来自 watch 再次把同一个名称送入队列，相同请求会被队列合并。

[interfaces.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/client/interfaces.go) 中的 `client.IgnoreNotFound` 会把 NotFound 转成 nil，其他错误原样返回。对象已经删除时，调和就应结束，而不是继续退避重试。

这里并没有出现 “edge-triggered” 一词。第 1 篇提到，官方控制器文档用循环对齐描述这套模型，而这份库的注释称为 level-based；两者表达的是同一件事。

### 为什么不用生成出来的 Go 类型

kubebuilder 会为 CRD 生成结构体，再传给 `For(&yourv1.HealthCheck{})`。本文改用 `unstructured.Unstructured`，以便在不引入代码生成的情况下，把 CRD YAML 和控制器代码放在一起理解。

之所以可行，是因为 [apimachinery v0.37.0 的 Scheme.ObjectKinds](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/runtime/scheme.go) 对 `Unstructured` 做了特殊处理：直接使用对象声明的 GVK，如果 Kind 或 Version 为空就报错。controller-runtime 的 `For` 会调用 `GVKForObject`，所以必须在 `For` 和 `Get` 之前调用 `SetGroupVersionKind`。如果把空的 Unstructured 交给 `For`，控制器会在启动时因缺少 Kind 而失败。

不要在这一版中搭配 Unstructured 使用 `ObjectReconciler`。该适配器会通过 `reflect.New` 创建新对象再执行 `Get`，新对象不会保留先前设置的 GVK。因此本文会自己实现 `Reconcile(ctx, req)`，并在函数内创建对象、设置 GVK。

整数通过 [NestedInt64](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/apis/meta/v1/unstructured/helpers.go) 读取。它只接受 `int64`，类型不符时会把实际类型写进错误信息。本文通过 client 读回的整数字段正是 int64。如果改用 `encoding/json` 把对象解到 `map[string]interface{}`，数字会变成 float64，调用这个函数就会报错；这是另一条解码路径，并非本文使用的 `r.Get`。

### 四个分支，每次都读全量

函数不会因为“这是一次 update 事件”就只修改 status，而是每次执行完整判断：

1. 调用 `Get`；如果对象不存在，就结束。
2. 如果已有 `deletionTimestamp`，就从 finalizer 列表中移除 `healthchecks.demo.example.com/cleanup` 并执行 `Update`，不再写 status。这里没有外部资源需要清理，移除 finalizer 就完成清理。
3. 如果还没有这个 finalizer，就补上并执行 `Update`，随后返回。metadata 的变化会再次触发入队，下一轮再写 status。
4. 比较 `spec.color` 与 `status.color`，以及 `status.observedGeneration` 与 `metadata.generation`。全部一致时直接返回，避免无意义的更新；否则写入 status 子资源。

本文将 `Ready` 条件写成 True 后就保持不变。只有原状态不是 True 时，`lastTransitionTime` 才取当前时间。因此颜色从 blue 改为 red 时，条件状态并未变化，时间戳要沿用旧值，只更新 `observedGeneration` 和 `status.color`。这就是第 4 篇所说规则在代码中的体现。

这里通过 `Status().Update` 更新 status 子资源，而不是用 `Update` 写整份对象。第 3 篇创建的 CRD 已启用 status 子资源，所以这次调用会走独立端点。schema 中没有声明的字段会被裁掉，因此 OpenAPI 定义中必须包含 `observedGeneration` 和 `conditions`。

本文的进程使用你的 kubeconfig；在 kind 中，它通常拥有管理员权限。如果第 7 篇的只读实验资源还在，不要用那个 token 启动控制器，因为它不能写 status。生产环境应改用专用 ServiceAccount，为 `healthchecks` 授予 get、list、watch，为 `healthchecks/status` 授予 update 和 patch；本文不再重复定义 Role。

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

它不会创建 Pod，也不会写 ownerReferences；归属关系和级联删除已在第 5 篇介绍。HealthCheck 没有子对象，因此删除时也没有需要等待的级联操作。这里的 finalizer 只是为了直观展示：控制器进程停止后，删除会被卡住。

它不使用 Server-Side Apply。使用管理员 kubeconfig 时，直接 `Update` status 子资源足以完成实验；第 6 篇的 field manager 仍留在 ConfigMap 示例中。如果另一个进程也在修改同一份 status，本进程会收到冲突错误并返回。按照 reconcile.go 的约定，非空 error 会触发退避重试，这次失败也是合理的；第一版没有必要通过强制覆盖来掩盖冲突。

它也不设置 `RequeueAfter`。`spec.color` 不会在集群外自动变化；spec 一旦修改，watch 就会重新把对象名称送入队列。固定周期轮询反而可能掩盖错误的比较条件，导致状态已经一致时仍持续写入 status。

`Named("healthcheck")` 不是功能开关。如果不调用 `Named` 且 builder 能解析 GVK，v0.25.3 会把 Kind 转成小写作为控制器名，因此 `HealthCheck` 最终仍是 `healthcheck`。这里显式写出名称，是为了避免日志中的控制器名依赖这条默认规则。

如果实验中出现 `status.observedGeneration` 的类型错误，先确认数据是通过 `r.Get` 读取的，而不是由 `json.Unmarshal` 解到 `map[string]interface{}`。后者会把整数解析为 float64，`NestedInt64` 会拒绝并报告实际类型。此时不应通过修改 CRD 的 format 来掩盖问题。



### 这份 CRD 以后怎么被健康检查读

这个对象的契约很简单：`spec.color` 保存期望值，`status.color` 保存控制器确认过的值，`status.conditions` 中状态为 `True` 的 `Ready` 条件表示两边已经一致，此时 `observedGeneration` 应等于对应的 `metadata.generation`。系列二编写 Lua health 检查时会直接读取这个条件；如果条件缺失，或 `observedGeneration` 落后于 generation，都应判定为尚未就绪，不能继续沿用上一次的 Healthy。本文不实现 Lua，也不在 Argo CD 中注册该资源。

## 动手实验

先确认 Go 版本；如果 `go version` 低于 1.26，请先停止。controller-runtime v0.25.3 的 go.mod 声明版本为 1.26.0，本文不提供安装包地址。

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

`go get` 会根据 v0.25.3 的 go.mod 引入 `k8s.io/* v0.37.0`。不要把版本改成会漂移的 `latest`。完成后另开一个终端操作集群。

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

预期 generation 为 1，`status.color` 为空。这说明在没有控制器运行时，声明不会自行变成现状。

### 实验 2：跑起来之后对齐

启动 `go run .`。日志中应依次出现添加 finalizer 和更新 status；具体文字格式可能随 zap 变化，不必逐字一致。然后运行：

```bash
kubectl get healthcheck sample -o jsonpath='gen={.metadata.generation} obs={.status.observedGeneration} color={.status.color} ready={.status.conditions[0].status} reason={.status.conditions[0].reason} fin={.metadata.finalizers[0]}{"\n"}'
```

预期 `gen` 与 `obs` 相等，color 为 blue，ready 为 True，reason 为 ColorObserved，finalizer 为 `healthchecks.demo.example.com/cleanup`。先记下当前的 `lastTransitionTime`。

改期望值：

```bash
kubectl patch healthcheck sample --type=merge -p '{"spec":{"color":"red"}}'
```

再次运行同一条 jsonpath。预期 generation 比之前大 1，observedGeneration 追上新值，color 变为 red，ready 仍为 True，`lastTransitionTime` 也保持不变。如果时间戳变了，说明代码把条件当作发生了一次新的状态转换，应回头检查 Ready 是否一直为 True。

### 实验 3：没有进程，删除会停住

如果控制器仍在运行，删除对象时进程会及时移除 finalizer，对象随即消失。要观察删除卡住的情况，必须先确保对象已经带有 finalizer，再停止进程；因为 finalizer 正是由控制器添加的，不可能先停进程再让对象带上它。正确顺序是：

1. 保证 `go run .` 正在跑，对象上已经有 finalizer。
2. 停掉 `go run .`。
3. 再删除。

```bash
kubectl delete healthcheck sample --wait=true --timeout=20s
```

预期命令会超时，而对象仍然存在，`deletionTimestamp` 已设置，finalizer 也还在。这正是第 5 篇展示的行为；这一次阻止删除的是控制器尚未移除的 finalizer，而不是 API Server 的演示字符串。

重新运行 `go run .`。预期日志出现 finalizer removed，对象随后自动消失，无需再次执行 delete。

### 清理

停掉 `go run .`，然后：

```bash
kubectl delete healthcheck sample --ignore-not-found --wait=false
kubectl patch healthcheck sample --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]' --ignore-not-found || true
kubectl delete crd healthchecks.demo.example.com --ignore-not-found
```

如果对象已在实验 3 中消失，patch 失败可以忽略。不要在控制器仍运行时手工移除 finalizer，否则会跳过控制器的清理流程。本文没有外部资源，因此停止进程后再手工移除是安全的。

## 常见误区与排障

| 现象 | 原因 | 处理 |
|---|---|---|
| `go run` 立刻因 missing kind 退出 | `For` 拿到的 Unstructured 没有 GVK | 在 `For` 之前 `SetGroupVersionKind` |
| status 一直空，日志没有 status updated | 控制器没用这份 kubeconfig，或 CRD 还没 Established 就启动了 | 先 wait Established，再在能 `kubectl get` 的同一环境里 `go run` |
| 修改 color 后 observedGeneration 不变 | 进程未运行，或 `Status().Update` 报错但尚未查看日志 | 非空 error 会触发退避重试；先检查日志中的 conflict 或 schema 错误 |
| lastTransitionTime 每次 patch 都变 | 每次都 `time.Now()`，没有沿用已经是 True 的条件 | 按本篇那样只在状态不是 True 时刷新 |
| 删除一直卡住 | 进程停了，finalizer 还在 | 这是预期。启动进程让它摘，或确认进程已死之后再手工摘 |
| 使用第 7 篇的 reader 运行控制器 | 该账号不能写 status | 实验使用管理员 kubeconfig，生产环境则创建专用 ServiceAccount |

## 自测题

1. `Reconcile` 的 `Request` 里为什么看不到“这次是删除还是更新”？
2. 对象已从 API 删除时，为什么要 `IgnoreNotFound`，而不是把错误返回去？
3. 颜色从 blue 改成 red，Ready 一直是 True。`lastTransitionTime` 应该变吗？
4. 停掉进程再删除 `HealthCheck`，对象为什么还在？
5. 系列二的 Lua 健康检查应当读哪个字段，才不会把过期的 Ready 当成当前健康？

<details markdown="1"><summary>答案</summary>

1. v0.25.3 将调和定义为 level-based。请求只包含名称和命名空间，工作队列还会合并相同请求，因此函数必须自行 `Get` 当前对象，再判断 deletionTimestamp、spec 和 status。
2. `IgnoreNotFound` 会把 NotFound 转成 nil。返回非空 error 会导致指数退避重试；对象已经不存在，再试也无法读到，因此应直接结束。
3. 不应变化。`lastTransitionTime` 记录条件状态的转换；True 没有变成 False 或 Unknown，因此时间戳保持不变，需要更新的是 `status.color` 和 `observedGeneration`。
4. 对象上仍有 `healthchecks.demo.example.com/cleanup`。API Server 只有在 finalizer 列表为空后才会真正删除对象；进程停止后，没有控制器负责移除这个 finalizer。
5. 应读取 `status.conditions` 中 Ready 的状态，同时确认 `status.observedGeneration` 是否等于 `metadata.generation`。如果只看到上一次的 True，而 generation 已经向前推进，这就是第 4 篇所说的过期条件。

</details>

## 延伸阅读与参考资料

- [controller-runtime v0.25.3 reconcile.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/reconcile/reconcile.go)：`Request` 只有名字；调和是 level-based；非空 error 会退避，`TerminalError` 除外。
- [controller-runtime v0.25.3 interfaces.go](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/client/interfaces.go)：`IgnoreNotFound` 只吞掉 NotFound。
- [controller-runtime v0.25.3 builder](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/pkg/builder/controller.go)：`For` 声明被调和的对象类型，并用该对象的 GVK 建立 watch。
- [controller-runtime v0.25.3 go.mod](https://github.com/kubernetes-sigs/controller-runtime/blob/v0.25.3/go.mod)：`go 1.26.0`，`k8s.io/*` 为 `v0.37.0`。
- [apimachinery v0.37.0 scheme.go](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/runtime/scheme.go)：Unstructured 使用对象上已填写的 GVK。
- [apimachinery v0.37.0 unstructured helpers](https://github.com/kubernetes/apimachinery/blob/v0.37.0/pkg/apis/meta/v1/unstructured/helpers.go)：`NestedInt64` 只接受 int64。

## 下一篇预告

系列一到此结束。系列二将从 Argo CD 的组件讲起；介绍 Lua 健康检查时，会再次用到本文的 `HealthCheck`。只有 Ready 为 True，且 `observedGeneration` 已追上 generation，才算健康。
