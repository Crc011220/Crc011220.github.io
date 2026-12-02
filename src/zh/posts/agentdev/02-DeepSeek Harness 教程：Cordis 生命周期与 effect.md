---
icon: pen-to-square
date: 2026-11-19
category:
  - Learning Records
tag:
  - Notes
---

# 02 · Cordis 生命周期与 effect：卸载为什么不会泄漏

> DeepSeek Harness 教程 · 第 2 课
> 上一课：[01 · 从零理解 Cordis：ctx、on、effect 到底是什么](<./01-DeepSeek Harness 教程：Cordis 插件框架.md>)
> 前置：[00 · 读源码够用的 TypeScript 语法](<./00-DeepSeek Harness 教程：TypeScript 前置语法.md>)

上一篇拆开了 `ctx`、`ctx.on` 和 effect 的表面行为，最后指出一句：`ctx.on` 内部就是 `ctx.effect`。这篇钻进 `vendor/cordis/src/fiber.ts`（842 行），把这句话落到实处：**卸载到底是怎么保证不泄漏的，以及有哪几个坑**。

## 一、先看 20 行代码

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'lifecycle-demo'

function heartbeat(ctx: Context) {
  console.log('heartbeat plugin loading')
  ctx.effect(() => {
    const timer = setInterval(() => console.log('tick'), 200)
    return () => {
      clearInterval(timer)
      console.log('heartbeat cleaned up')
    }
  })
}

export function apply(ctx: Context) {
  // 挂一个子插件，把它的 fiber 留着，稍后手动销毁
  const fiber = ctx.plugin(heartbeat)

  // 这个 700ms 的定时器本身也是一个 effect：
  // 如果本插件先被卸载，回调会被取消，而不是在一个已死的 app 上执行
  ctx.effect(() => {
    const timer = setTimeout(async () => {
      await fiber.dispose()
      console.log('disposed')
      process.exit(0)
    }, 700)
    return () => clearTimeout(timer)
  })
}
```

输出：

```
heartbeat plugin loading
tick
tick
tick
heartbeat cleaned up
disposed
```

三个关键点，全在输出里：

1. `ctx.plugin(fn)` 把一个**来自代码的**函数挂成插件，和 YAML loader 为每个配置项做的事完全相同。函数插件不需要 `apply` 方法，Cordis 直接调用。返回值是一个 **fiber**——已加载插件实例的运行时句柄。
2. effect 的 body 在**加载期**跑，它返回的 disposer 在**卸载期**跑。生命周期和插件一致的资源，你永远不需要自己调 disposer。
3. `fiber.dispose()` 会等所有清理完成（**包括异步 disposer**）才返回，并且递归卸载它挂的所有子插件。

## 二、effect 的本质

```ts
effect(execute: () => Effect, label?: string): Disposable<Promise<void>>
```

一行定义：**执行一个函数，把它产出的清理逻辑登记到这个 fiber 名下。**

源码里的实现（简化）：

```ts
effect(execute: () => Effect, label = 'anonymous'): any {
  this.assertActive()
  if (this.state === FiberState.UNLOADING) {
    throw new CordisError('INACTIVE_EFFECT')
  }

  const disposables: Disposable[] = []
  let disposing = false
  let disposalTask: void | Promise<void>
  const dispose = () => {
    if (disposing) return disposalTask        // 幂等
    disposing = true
    ...
  }
}
```

注意 `execute` 是**立即执行**的，不是延迟注册。`ctx.effect(fn)` 调用时 `fn` 就跑了，产出 disposer，然后被收集。这一点和 React 的 `useEffect` 一模一样——都是「现在跑，之后清」。

区别在于 React 按组件生命周期、依赖数组触发重跑；Cordis 按插件生命周期，插件活着 effect 就活着。

## 三、五种 effect 返回形态

这是文档没细说、但源码里明确支持的部分。`_execute()` 里有一串类型判断：

```ts
const effect: Effect = runner.execute.call(this)
if (typeof effect === 'function') {
  return runner.collect(effect)              // ① 单个 disposer
} else if (isNullable(effect)) {
  // return                                   ② 什么都不返回
} else if (!isObject(effect)) {
  throw new TypeError('Invalid effect')
} else if ('then' in effect) {
  return effect.then(safeCollect)            // ③ Promise<disposer>
} else if (Symbol.iterator in effect) {
  const iter = effect[Symbol.iterator]()     // ④ 同步生成器
  while (true) {
    const result = iter.next()
    safeCollect(result.value)                //   每 yield 一个收集一个
    if (result.done) return
  }
} else if (Symbol.asyncIterator in effect) {
  const iter = effect[Symbol.asyncIterator]() // ⑤ 异步生成器
  return (async () => {
    while (true) {
      if (runner.epoch !== oldEpoch) return   //   卸载了立刻停
      const result = await iter.next()
      safeCollect(result.value)
      if (result.done) return
    }
  })()
}
```

| 形态 | 写法 | 用途 |
|---|---|---|
| ① 单 disposer | `return () => clearInterval(t)` | 最常见 |
| ② 无返回值 | 不需要清理 | 纯注册（`ctx.on` 已自动管） |
| ③ Promise | `return openDb().then(db => () => db.close())` | 异步资源 |
| ④ 同步生成器 | `function* () { yield d1; yield d2 }` | 一次注册多个清理 |
| ⑤ 异步生成器 | `async function* () { ... }` | 长清理过程，逐段登记 |

第 ⑤ 种最有意思：`await iter.next()` 之间可以插长耗时操作，而且每 yield 一个就立刻登记一个 disposer，不用等整个清理函数跑完。**如果清理过程中插件被卸载，`epoch` 变了，循环立刻返回**——不会在一个已死实例上继续干活。

## 四、幂等与守卫

两个防线，都在 `effect()` 开头和 disposer 里：

```ts
this.assertActive()                                  // uid === null 就抛
if (this.state === FiberState.UNLOADING) {
  throw new CordisError('INACTIVE_EFFECT')           // V6 补丁加的
}
```

- `assertActive()`：fiber 已销毁就别再注册了，直接抛 `INACTIVE_EFFECT`。
- `UNLOADING` 守卫：**正在卸载时不允许创建新 effect**。这是 DeepSeek 打的 V6 补丁之一。没有这道防线，清理逻辑里如果有异步回调又去注册了个 effect，这个 effect 会逃出本次 unload 的快照，永远没人清理它——典型泄漏。

幂等性：

```ts
let disposing = false
const dispose = () => {
  if (disposing) return disposalTask    // 第二次调用返回同一个 Promise
  disposing = true
  ...
}
```

多次调用同一个 disposer 是 no-op，返回同一个 task。所以 `fiber.dispose()` 被并发调用两次是安全的。源码注释原话：*Public effect disposers remain single-shot, but structural owners and outer effects must still be able to join a cleanup that another caller started.*

## 五、状态机

每个已加载的插件实例都有一个 fiber，状态流转如下：

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> LOADING: 依赖就绪
    LOADING --> ACTIVE: apply 完成
    LOADING --> FAILED: apply 抛错 / 配置校验失败
    ACTIVE --> UNLOADING: dispose 或配置变更
    UNLOADING --> DISPOSED: disposer 全部跑完
    DISPOSED --> [*]
```

> 状态每次转换都会发出 `internal/status` 事件。

- **PENDING**：已声明，但所需服务还没就绪。第 3 章讲 `inject` 之后你会经常见到它。
- **LOADING / ACTIVE**：`apply` 正在跑 / 已跑完。
- **FAILED**：`apply` 抛异常，或配置校验失败。
- **UNLOADING / DISPOSED**：disposer 正在跑 / 全部拆完。

`uid` 从非 null 变成 null 是「已销毁」的唯一标志，`assertActive()` 就查这个。

**实践中 90% 的「我的插件没输出」都是 PENDING。** 缺依赖时插件不会报错，只会静默停在那里等。第 6 章会用 HMR 的诊断面板看这个状态。

## 六、卸载顺序：两条规则

`_unload()` 的实现（简化）：

```ts
private async _unload() {
  // 规则一：先等所有依赖方卸载完
  while ([...this.provisions].some(impl => impl.dependents.size)) {
    await new Promise<void>((resolve) => this._release = resolve)
  }

  // 规则二：多个 effect 并发清理
  await Promise.all(this._disposables.clear().map(async (dispose) => {
    try {
      await composeError(async (info) => {
        await Promise.resolve()
        info.error = new Error()
        await runDisposable(dispose)
      }, this._runner.getOuterStack)
    } catch (reason) {
      this.ctx.logger.error(reason)      // 一个清理失败不阻断其他
    }
  }))
  ...
}
```

**规则一：依赖方先死，提供方后死。**

注释写得很清楚：*Dependents are notified when this fiber leaves ACTIVE, but may still access its services during their own teardown, so the effects of this fiber are only disposed after every dependent has unloaded.*

意思是 B 依赖 A 提供的服务，B 卸载时可能还在调 `ctx.a`，所以 A 的 disposer 必须等 B 全部拆完才能跑。这一条保证了 teardown 期间不会访问到已销毁的服务。Spring 里对应的概念是 `@DependsOn` + 销毁顺序，但 Spring 的默认销毁顺序是按 bean 创建的**逆序**，不保证按依赖图逆序——依赖关系复杂时容易踩。

**规则二：多个 effect 并发清理，单个 effect 内逆序串行。**

`Promise.all(...)` 说明不同 effect 之间是并发的。而单个 disposer 里如果产出多个清理项（生成器形态），`effect()` 内部是链式串行：

```ts
for (const disposable of disposables.splice(0).reverse()) {
  if (task) {
    task = task.then(() => runDisposable(disposable))   // 串行等待
  } else {
    const result = runDisposable(disposable)
    ...
  }
}
```

所以官方文档那句「disposer 按注册顺序的逆序启动，但多个异步 disposer 会并发运行」的准确含义是：

- **跨 effect**：并发
- **同 effect 内多个 disposer**：逆序串行

**推论**：如果拆除步骤有严格顺序要求（先断连接再关句柄），必须放进**同一个** disposer 内部依次 `await`，不能拆成两个 `ctx.effect()` 指望它们按顺序执行。

另外注意 `Promise.all` 里每个都套了 try/catch，只 log 不抛——**一个清理失败不会阻断其他清理**。这是很关键的设计，否则一个插件的 bug 会导致整个容器拆不干净。

## 七、这些 API 本身已经是 effect

大部分时候你不需要手写 `ctx.effect()`：

| API | 自动清理行为 |
|---|---|
| `ctx.on(event, listener)` | 监听器在卸载时移除 |
| `ctx.plugin(child)` | 子插件随父插件一起 dispose |
| `ctx.tools.register(...)` | harness 注册表把返回的 disposer 挂到调用插件上 |
| 服务注册 | 属于 effect，随插件撤销 |

`ctx.effect()` 只留给 Cordis 管不到的**外部资源**：定时器、数据库连接、文件 watcher、网络 socket、原生句柄。

**判断方法**：这个资源是「通过 Cordis API 得到的」还是「我自己 new 出来的」？前者自动管，后者包 effect。

## 八、三个真实陷阱

### 陷阱一：异步 disposer 并发，顺序不可控

```ts
// 错误：两个 effect 清理顺序不确定
ctx.effect(() => {
  const conn = connect()
  return () => conn.close()
})
ctx.effect(() => {
  const sub = conn.subscribe()
  return () => sub.unsubscribe()      // 可能先于 conn.close() 执行
})
```

修法：合并成一个 effect，内部串行。

### 陷阱二：清理期注册 effect 会抛错

V6 补丁之后，`UNLOADING` 状态下调 `ctx.effect()` 直接抛 `INACTIVE_EFFECT`。如果你的清理逻辑里有异步回调想去注册点什么，会炸。正确做法是在 effect body 里一次性登记完。

### 陷阱三：只在 effect body 里拿资源

```ts
// 错误：资源在 body 外获取，泄漏
const timer = setInterval(...)
ctx.effect(() => () => clearInterval(timer))

// 正确：资源在 body 内获取
ctx.effect(() => {
  const timer = setInterval(...)
  return () => clearInterval(timer)
})
```

差别在于：body 内的资源，如果 body 本身抛异常，前半段已登记的清理仍会被收集（V6 的「同步 setup 失败回滚」）。body 外的资源不在框架视野里。

## 九、和 Spring 的对比

| 维度 | Spring | Cordis |
|---|---|---|
| 清理声明 | `@PreDestroy` 方法 | effect 返回 disposer |
| 谁负责调用 | 容器反射调用，但清理内容靠人写 | 容器按 owner list 撤销，注册即担保 |
| 异步清理 | 不原生支持 | 原生支持，`dispose()` 等待完成 |
| 销毁顺序 | 创建逆序（可配 `@DependsOn`） | 依赖图逆序（机制保证） |
| 无法卸载 | bean 活到容器关闭 | 任意时刻可卸，HMR 依赖此能力 |
| 清理失败 | 默认中断销毁流程 | log 后继续，不阻断其他清理 |

最后一行值得单独说：Spring 销毁阶段抛异常会中断剩余 bean 的销毁（`DefaultSingletonBeanRegistry.destroySingletons` 里的异常会向上抛）。Cordis 选择吞掉并继续，因为它的定位是运行时宿主——一个第三方插件的 bug 不能把整个进程的清理搞崩。

## 十、本课涉及的 TypeScript 语法

这一篇的代码比上一篇难，因为直接读的是框架内部实现。六个卡点，点这里看详解：[00 · TypeScript 前置语法](<./00-DeepSeek Harness 教程：TypeScript 前置语法.md>)。

| 写法 | 一句话解释 |
|---|---|
| `ctx.effect(() => { ... return () => {...} })` | 外层箭头函数立即执行，`return` 出去的那个函数是 disposer。闭包让它记住了 `timer` |
| `let disposalTask: void \| Promise<void>` | `\|` 表示"或"：要么没有返回值，要么返回一个异步任务 |
| `Disposable<Promise<void>>` | 泛型。一个清理函数类型，调用后返回 Promise，`await` 它就知道啥时候清完 |
| `function* () { yield d1 }` | 生成器，一次交出一个 disposer，暂停等下次 `.next()` |
| `if (this.state === FiberState.UNLOADING)` | 枚举比较，`FiberState` 是 enum，枚举值是数字常量 |
| `'then' in effect` | `in` 判断对象有没有这个属性名，不是判断值 |
| `content is RetainableBlock[]` | 类型守卫，返回 true 时编译器把参数类型收窄 |
| `new Promise<void>((resolve) => this._release = resolve)` | 手写一个"等别人来放行"的 Promise，别处调 `this._release()` 就继续 |

## 十一、自测

1. `ctx.effect(() => {...})` 那个函数什么时候执行？它 `return` 的函数什么时候执行？
2. 为什么 `return clearInterval(t)` 和 `return () => clearInterval(t)` 结果完全不同？
3. 同一个 effect 的 disposer 调两次会清理两次吗？`fiber.dispose()` 会等异步清理完成吗？
4. 一个 fiber 上有三个 effect，全部卸载时清理顺序是什么？如果三步清理必须严格串行，该怎么写？
5. `INACTIVE_EFFECT` 这个错误在什么时候抛？

### 答案

**第 1 题：body 和 disposer 各自什么时候执行？**

**body 立即执行**，不是延迟注册。`ctx.effect(fn)` 调用时 `fn` 就跑完了。

**disposer 在卸载时执行**，而且有三种触发方式：插件卸载、你手动调用 `ctx.effect()` 的返回值、或者父 fiber 被销毁。

实测（第 2 课）的 `effect-order.ts` 输出：

```
  [1] 注册
  [2] 注册
  [3] 注册          ← 三个 body 立刻按序跑完
--- 卸载整个插件 ---
  [3] 清理
  [1] 清理          ← disposer 逆序跑
```

body 里的 `console.log('注册')` 和执行清理时的 `console.log('清理')` 出现在不同时间点，一眼能看出区别。

**第 2 题：为什么差一个箭头函数结果完全不同？**

因为 `clearInterval` 的**返回值是 `undefined`**。

```ts
return clearInterval(t)          // 先执行清理 → 返回 undefined → 框架收到 undefined
return () => clearInterval(t)    // 返回一个函数 → 框架存起来，以后调
```

第一种写法有两个后果：定时器**当场就被清了**（还没开始 tick），而且框架拿到 `undefined`，登记了个空气。卸载时无清理可做。

实测对比：

```
--- 写法 1：正确 ---
  [A] 创建 timer
--- 写法 2：错误 ---
  [B] 创建 timer
  [A] tick
  [A] tick
  [A] tick          ← B 一次 tick 都没有
```

**规则**：effect 必须返回 `function`，不能返回函数调用的结果。

这也是我那个错误实验跑出「进程挂了 4 分 23 秒不退出」的原因——B 的定时器没人清，一直占着事件循环。

**第 3 题：disposer 幂等吗？`dispose()` 会等异步吗？**

**幂等**。源码里有个 `disposing` 标志：

```ts
let disposing = false
const dispose = () => {
  if (disposing) return disposalTask     // 第二次直接返回同一个 Promise
  disposing = true
  ...
}
```

调两次不会重复清理，第二次返回的是同一个 Promise。

**会等异步**。`fiber.dispose()` 返回 `Promise<void>`，文档注释：*dispose this fiber: unload the plugin, then settle once cleanup finished*。第 1 课的心跳实验里，输出顺序是「heartbeat cleaned up」在前、「disposed」在后，证明 `await fiber.dispose()` 确实等到了子插件的异步清理完成。

这是 HMR 能安全重挂的前提——没清干净就重挂，监听器会翻倍。

**第 4 题：清理顺序是什么？要串行怎么办？**

**跨 effect：并发。** `_unload()` 里是：

```ts
await Promise.all(this._disposables.clear().map(async (dispose) => {...}))
```

`Promise.all` 就是并发。实测里 `[3]` 和 `[1]` 几乎同时打印，看不出先后。

**同一 effect 内多个 disposer：逆序串行。** 生成器形态产出多个 disposer 时，effect 内部用 `task = task.then(...)` 链起来，一个一个 await。

**要严格串行怎么办**：**合并成一个 disposer，在里面依次 await**。

```ts
// 错：两个 effect，谁先谁后不确定
ctx.effect(() => { const conn = connect(); return () => conn.close() })
ctx.effect(() => { const sub = conn.subscribe(); return () => sub.unsubscribe() })

// 对：一个 effect，内部串行
ctx.effect(() => {
  const conn = connect()
  const sub = conn.subscribe()
  return async () => {
    await sub.unsubscribe()
    await conn.close()
  }
})
```

**原则**：拆成两个 effect 就意味着放弃顺序保证。

**第 5 题：`INACTIVE_EFFECT` 什么时候抛？**

两个时机，都在 `effect()` 开头的两道守卫：

```ts
this.assertActive()                            // ① uid === null 就抛
if (this.state === FiberState.UNLOADING) {
  throw new CordisError('INACTIVE_EFFECT')     // ② 正在卸载时抛
}
```

① **fiber 已经销毁**（`uid` 被清成 `null`）还去注册 effect。
② **fiber 正在卸载**（`UNLOADING` 状态）时注册新 effect。

第 ② 条是 dsh 的 **V6 补丁**加的。没有它，清理逻辑里如果有异步回调又去注册了个 effect，这个 effect 会逃出本次 unload 的快照，永远没人清它——典型泄漏。

**实践推论**：清理函数里不要再注册 effect。所有注册都应该在 `apply` 或 effect body 里一次性完成。

## 十二、小结

三条要记住：

1. **effect = 现在执行 + 之后清理**。body 立即跑，disposer 在卸载时跑，生命周期与插件绑定。
2. **卸载顺序有两条规则**：依赖方先死提供方后死；跨 effect 并发、同 effect 内逆序串行。要顺序就合并到一个 disposer 里。
3. **`dispose()` 是可等待的**，等所有异步清理完成才返回。这是 HMR 能安全重挂的前提——不清干净就重挂，监听器会翻倍。

上一课说 Cordis 的本体只有 2865 行，其中 `fiber.ts` 独占 842 行。读完这一课你应该明白为什么：**整个框架的价值密度都堆在这个文件里**。别的文件是 API 表面，`fiber.ts` 是保证。

下一课：服务——`Service` 基类、`ctx.<key>` 怎么注册，以及 `inject` 依赖解析如何决定加载顺序。
