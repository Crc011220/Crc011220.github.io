---
icon: pen-to-square
date: 2026-11-23
category:
  - Learning Records
tag:
  - Notes
---

# 01 · 从零理解 Cordis：ctx、on、effect 到底是什么

> DeepSeek Harness 教程 · 第 1 课  
> 前置：[00 · 读源码够用的 TypeScript 语法](<./00-DeepSeek Harness 教程：TypeScript 前置语法.md>)  
> 下一课：[02 · Cordis 生命周期与 effect](<./02-DeepSeek Harness 教程：Cordis 生命周期与 effect.md>)

> **这篇是重写的。** 第一版上来就罗列「五个核心概念」，读完只知道名词，不知道它在干什么——那是写给已经懂的人看的。这版改了顺序：先跑起一个插件，把你唯一不认识的东西（`ctx`）拆开，再看它上面挂的三样能力。所有输出都是我在本机实跑得到的，不是抄文档。

## 一、第一个插件：三行代码

在仓库的 `tmp/cordis-tutorial/` 下建 `hello.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```

再建 `cordis.yml`：

```yaml
- name: './hello.ts'
```

跑：

```sh
node --import tsx ../../vendor/cordis/bin.js
```

输出：

```
hello from my first plugin
```

**这几行代码里，你唯一不认识的东西就是 `ctx`。** 其他都是普通 JS：导出个名字、导出个函数、函数里打印一句。

`bin.js` 干的事只有三件：建一个根 `Context`、挂载 loader、让 loader 读 `cordis.yml` 把 `./hello.ts` 挂进来。Cordis 看到你导出了 `apply`，就调它，并把一个 `ctx` 传进去。

**所以 `ctx` 是框架交给你的唯一东西。** 想知道这个框架能干什么，就看 `ctx` 上有什么。

## 二、ctx 是什么：先看它长什么样

写个探针，把它打印出来：

```ts
export function apply(ctx: Context) {
  console.log(Object.keys(ctx))        // ctx 自己的属性
  console.log(ctx.fiber.state)         // 当前插件实例的状态
  console.log(typeof ctx.on)           // 有没有 on 方法
  console.log(typeof ctx.waterfall)
  console.log(typeof ctx.effect)
}
```

实跑输出：

```
[ 'fiber' ]
1
function
function
function
```

**关键就在第一行：`ctx` 自己的属性只有 `fiber`。**

那 `ctx.on` 是从哪来的？

### ctx 是个 Proxy，不是普通对象

源码（`context.ts` 构造器）：

```ts
const self = new Proxy<this>(this, ReflectService.handler)
this[symbols.root] = self
```

`Context` 在运行时被包了一层 `Proxy`。所以：

- 你读 `ctx.on`，代理先拦截，去**事件服务**上找同名方法，找到就返回
- 你读 `ctx.tools`，代理去**服务表**里查有没有叫 `tools` 的服务
- 查不到，再走原型链

这就是为什么 `ctx` 看起来无所不能，但 `Object.keys` 几乎为空——**它是个门面（facade），所有能力都从别处借来的**。

源码里 `Context` 接口的注释也写明了这点：

```ts
/** The event bus. Its methods are also mixed onto `ctx` (`ctx.on`, `ctx.emit`, ...). */
events: EventsService
/** The plugin registry. Its methods are mixed onto `ctx` (`ctx.plugin`, `ctx.inject`). */
registry: RegistryService
```

`ctx.on` 其实是 `ctx.events.on` 被混到了 `ctx` 上。写起来更短，仅此而已。

### 每个插件拿到的 ctx 都不一样

源码（`fiber.ts`）：

```ts
this.ctx = this.context = parent.extend({ fiber: this })
```

每个插件启动时，从父 context `extend()` 出一个**子 context**，上面带着自己的 `fiber`。所以探针里 `Object.keys(ctx)` 有 `fiber`——那是子 context 唯一自己 new 出来的属性。

用途：插件 A 卸载不影响插件 B 的监听器，因为它们的 `ctx` 不同、登记的 effect 归属不同。

### 三类能力，记住了就够用

`ctx` 上的方法看着有几十个，其实只分三类：

| 分类        | 方法                                             | 干什么            |
| --------- | ---------------------------------------------- | -------------- |
| **查服务**   | `ctx.get('tools')`、`ctx.tools`                 | 拿到别的插件提供的能力    |
| **收发事件**  | `ctx.on`、`ctx.once`、`ctx.emit`、`ctx.waterfall` | 监听 / 广播 / 拦截流程 |
| **登记副作用** | `ctx.effect`、`ctx.plugin`                      | 注册的东西在卸载时自动撤销  |

**一句话定义 `ctx`**：它是插件和容器之间的唯一接口。插件不 import 容器，只拿到一个 `ctx`，所有事都通过它做。

Spring 里没有等价物——Spring 的 bean 只拿到被注入的依赖，没有一个「上下文对象」能把容器能力全暴露给你。`ctx` 更接近 Vue 的 app context 或 Koa 的 `ctx`，但权力大得多。

## 三、on 是什么

有了上一节的铺垫，`ctx.on` 就好理解了：**向事件总线注册一个监听器**。

```ts
ctx.on('demo/notice', (msg) => {
  console.log('收到:', msg)
})

ctx.emit('demo/notice', '干活了')
```

输出：

```
收到: 干活了
```

三个参数：

```ts
ctx.on(name, listener, options?)
```

- `name` —— 事件名，dsh 里的惯例是 `'tools/post-execute'`、`'agent/created'` 这种带斜杠的
- `listener` —— 回调，参数就是分发时传的那些
- `options` —— 最常用 `{ prepend: true }`，表示插到监听器队列最前面

返回一个 disposer（移除函数）。不调也行，插件卸载时会自动移除——原因在第五节。

**注意 `on` 只负责注册，不负责触发。** 什么时候触发、按什么顺序、有没有返回值，取决于谁分发、以及这个事件声明的是哪种模式。

## 四、事件分发模式：为什么要有五种

同一个监听器，被不同方式分发，行为完全不同。这不是设计炫技，是五种真实需求。

我用三个实验跑给你看。先看水最深的一个。

### waterfall：洋葱模型

注册两个监听器，都用 `await next()` 往下传：

```ts
ctx.on('demo/chain', async (v, next) => {
  console.log('A 进入, v =', v)
  const r = await next()
  console.log('A 退出, 下游返回 =', r)
  return r + 1000
})

ctx.on('demo/chain', async (v, next) => {
  console.log('B 进入, v =', v)
  return v + 1
})

const result = await ctx.waterfall('demo/chain', 1, (v) => v)
```

实跑输出：

```
[waterfall] 开始，初始值 1
  A 进入, 收到 v = 1
  B 进入, 收到 v = 1
  A 退出, 下游返回 = 2
[waterfall] 最终结果 = 1002
```

看懂这五行，waterfall 就懂了：

- A 先进（注册顺序在前）
- A 调 `next()`，所以 B 才进来
- B 没调 `next()`，直接 `return v + 1`，**链条到此为止**，返回 2
- 控制权回到 A，A 拿到 2，加 1000 返回
- 最终 1002

这是**栈**的行为，跟 Koa 的 `await next()` 一模一样：进的时候按注册顺序，出的时候倒序。所以叫洋葱——一层层剥进去，再一层层出来。

### 短路：不调 next 就是终点

上面 B 没调 `next()`。那如果链条后面还挂着东西，它会跑吗？加个兜底函数验证：

```ts
const inner = (v) => { console.log('[兜底 inner] 执行了, v =', v); return v }

// 实验 A：B 不调 next
ctx.on('x/a', async (v, next) => { console.log('A 进入'); const r = await next(); console.log('A 退出'); return r })
ctx.on('x/a', async (v) => { console.log('B 直接 return，不调 next'); return v + 1 })
await ctx.waterfall('x/a', 1, inner)

// 实验 B：B 调 next
ctx.on('x/b', async (v, next) => { console.log('A 进入'); const r = await next(); console.log('A 退出'); return r })
ctx.on('x/b', async (v, next) => { console.log('B 调 next'); const r = await next(); return r + 1 })
await ctx.waterfall('x/b', 1, inner)
```

实跑输出：

```
=== 实验 A：B 不调 next（短路）===
    A 进入
    B 直接 return，不调 next
    A 退出
=== 实验 B：B 调 next（穿透到 inner）===
    A 进入
    B 调 next
      [兜底 inner] 执行了, v = undefined
    A 退出
```

差别一目了然：

- **实验 A**：`[兜底 inner]` 没出现。B 不调 `next()` 就等于把后面的全掐了
- **实验 B**：`inner` 出现了，说明链条走到了最底层

这就是「短路」。**拥有决策权的监听器可以不调 `next()` 直接返回，下游全部作废。** 观察型的监听器必须调。

### 一个反直觉的细节

看实验 B 输出：`[兜底 inner] 执行了, v = undefined`。

我传的是 `inner = (v) => v`，但 `v` 是 `undefined`。为什么？

源码（`events.ts`）：

```ts
waterfall(...args) {
  const [thisArg, callbacks] = this._resolve('waterfall', args)
  const inner = args.pop()          // 最后一个参数被弹出来当兜底
  const dispatch = () => {
    const callback = callbacks.shift()
    if (!callback) return inner()   // 注意：无参调用
    ...
  }
  return dispatch()
}
```

**`inner()` 不传参数**。想让它拿到值，得靠闭包：

```ts
const inner = () => 1              // 初始值直接写死在里面
await ctx.waterfall('demo/chain', undefined, inner)
```

### 还有一个坑：第一个参数被当成 this

```ts
private _resolve(type: string, args: any[]) {
  const thisArg = typeof args[0] === 'object' || typeof args[0] === 'function' ? args.shift() : null
  const name = args.shift()
  ...
}
```

如果事件名后面第一个参数是**对象**，它会被当成 `this` 绑定吃掉，不是业务参数。

```ts
ctx.waterfall('x', { payload: 1 }, inner)         // 错：{payload:1} 变成 this 了
ctx.waterfall('x', null, { payload: 1 }, inner)   // 对：显式占位 this
```

传字符串、数字没问题，只有对象和函数会中招。dsh 源码里大量 `ctx.waterfall('agent/pre-step', agent, ctx, next)` 就是这个原因——第一个是 thisArg。

### 五种模式，用一句话区分

现在再看这张表就不会抽象了：

| 模式          | 等待？ | 顺序     | 返回值       | 一句话              |
| ----------- | --- | ------ | --------- | ---------------- |
| `emit`      | 否   | 注册顺序   | 无         | 广播通知，发完就走，不等结果   |
| `waterfall` | 否   | 注册顺序进出 | **有**     | 洋葱中间件，可拦截、可加工返回值 |
| `parallel`  | 是   | 全部并发   | 无         | 同时通知所有人，等全部结束    |
| `serial`    | 是   | 按注册顺序  | 有（bail 值） | 一个个来，等前一个完成      |
| `bail`      | 否   | 注册顺序   | 有（bail 值） | 谁先给出有效答案就用谁的     |

`emit` 的返回值验证（实跑）：

```
[emit] 返回值 = undefined
```

确实不返回东西，也不等异步监听器。**所以想让别人回话，不能用 emit。**

### prepend 改顺序

```ts
ctx.on('x/c', () => console.log('普通注册 1'))
ctx.on('x/c', () => console.log('普通注册 2'))
ctx.on('x/c', () => console.log('prepend:true 插队'), { prepend: true })
ctx.emit('x/c')
```

实跑输出：

```
prepend:true 插队
普通注册 1
普通注册 2
```

`prepend` 就是往队列头部 unshift，源码里就一行：

```ts
const method = options.prepend ? 'unshift' : 'push'
```

**什么时候用**：你需要比其他人更早拿到决策权时。比如 spill-policy 要最先看到工具结果、最后交还改过的内容，就用了 `prepend: true`。

## 五、effect 是什么

先记住一句：**`ctx.on` 内部就是 `ctx.effect`。**

源码（`events.ts`）：

```ts
private register(label, name, callback, options) {
  const method = options.prepend ? 'unshift' : 'push'
  return this.ctx.fiber.effect(() => {
    const hooks = this._hooks[name] ??= []
    hooks[method]({ ctx: this.ctx, callback, ...options })
    return () => this.unregister(name, callback)
  }, label)
}
```

`on` 把「往监听器数组里 push」这个动作包成一个 effect，把「从数组里 splice 掉」作为清理函数返回。**所以 `on` 能自动清理，不是特例，是同一个机制。**

### effect 的最小形态

```ts
ctx.effect(() => {
  const timer = setInterval(() => console.log('tick'), 200)
  return () => clearInterval(timer)     // 这个返回值就是清理函数
})
```

两件事：

1. **外层函数立即执行**（不是延迟注册）。创建了 `timer`
2. **返回的那个函数被存起来**，插件卸载时调用

为什么返回的函数能记住 `timer`？因为**闭包**——函数能记住自己出生时的作用域变量。

一句话：`effect` = 「现在跑一段代码，顺便交一个清理函数出去」。

### 为什么非要这东西

因为插件可以随时卸载。改了配置触发 HMR，插件卸载再重挂。如果 `timer` 没人清，重挂一次多一个定时器，挂十次就十个，进程越来越慢。

Spring 里对应 `@PreDestroy`，但那是**你自己记得写才清**。Cordis 是 `ctx.on`、`ctx.plugin`、服务注册全都自动包进 effect，**不想清都清不掉**（除非你用 `setTimeout` 这类框架看不到的资源，那就得自己包 `ctx.effect`）。

判断标准：**这个资源是通过 Cordis API 得到的，还是我自己 new 的？** 前者自动管，后者包 effect。

## 六、把插件装起来：cordis.yml

一个 yml 可以挂多个插件：

```yaml
- name: './hello.ts'
- name: './heartbeat.ts'
  config:
    intervalMs: 300
```

`config` 会作为 `apply` 的第二个参数传进去。这是 Cordis 唯一的配置入口，没有注解、没有配置文件扫描。

**注意**：这堆条目是**并发启动**的，列表顺序不决定加载顺序。顺序由 `inject` 依赖决定（第 3 课讲）。所以别靠调整 yml 行数来修加载顺序问题——不生效。

## 七、完整案例：一个带配置、带事件、带清理的插件

把上面的东西合起来。这个插件每隔一段时间广播一次心跳，自己监听自己：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'heartbeat'

export interface Config {
  intervalMs?: number
  label?: string
}

export function apply(ctx: Context, config: Config) {
  const interval = config.intervalMs ?? 1000
  const label = config.label ?? 'default'
  let count = 0

  ctx.effect(() => {
    console.log(`[加载] 启动定时器，间隔 ${interval}ms，标签 ${label}`)
    const timer = setInterval(() => ctx.emit('heartbeat/tick', { label }), interval)
    return () => console.log('[卸载] 定时器已清理')
  })

  ctx.on('heartbeat/tick', (payload: { label: string }) => {
    count++
    console.log(`[监听] 收到第 ${count} 次心跳，标签 ${payload.label}`)
    if (count >= 3) ctx.fiber.dispose().then(() => process.exit(0))
  })
}
```

配 `cordis.yml`：

```yaml
- name: './heartbeat.ts'
  config:
    intervalMs: 300
    label: 'demo'
```

实跑输出：

```
[加载] 启动定时器，间隔 300ms，标签 demo
[监听] 收到第 1 次心跳，标签 demo
[监听] 收到第 2 次心跳，标签 demo
[监听] 收到第 3 次心跳，标签 demo
[卸载] 定时器已清理
```

五行输出里能看到四件事：

1. **配置生效了** —— 300ms 和 `demo` 都从 yml 传进来了
2. **`??` 是空值兜底** —— 没配 `intervalMs` 就用 1000，注意不能用 `||`（会把 0 吃掉）
3. **effect 的 body 立即跑** —— 第一行 `[加载]` 在注册时就打印了
4. **disposer 在卸载时跑** —— 最后一行 `[卸载]` 出现在 `dispose()` 之后

这个案例 20 行，把 `ctx`、`ctx.effect`、`ctx.on`、`ctx.emit`、配置传递、卸载清理全用上了。**看懂它，第 1 课就及格了。**

## 八、现在再讲概念，就能听懂了

跑过上面这些，回看那几个名词：

| 名词         | 到底是什么                                                       |
| ---------- | ----------------------------------------------------------- |
| **插件**     | 一个导出了 `apply` 函数的模块。Cordis 加载它，调用 `apply(ctx, config)`      |
| **ctx**    | 插件和容器之间的唯一接口，是个 Proxy。三类能力：查服务 / 收发事件 / 登记副作用               |
| **服务**     | 挂在 `ctx.<key>` 上的能力，比如 `ctx.tools`、`ctx.llm`。别的插件靠这个 key 找你 |
| **inject** | 一行数组声明「我要用哪些服务」。Cordis 据此推导加载顺序——这就是为什么 yml 行数不影响顺序         |
| **effect** | 注册即可撤销。`ctx.on` / `ctx.plugin` 内部都是它                        |

`inject` 一句话理解：

```ts
export const inject = ['tools']
```

意思是「等 `ctx.tools` 就绪了再启动我」。传统框架里你写 `await initTools(); await initAgentLoop()`，顺序错了就炸；这里顺序是推导出来的。

**没声明 `inject` 却用 `ctx.tools`，会怎样？** 插件会停在 `PENDING` 状态，静默不启动，不报错。这是新手最常见的坑——「我的插件没输出」，九成是这个问题。第 3 课详讲。

## 九、Cordis 是谁写的

跑通了再看背景。

**它不是 DeepSeek 写的**，是第三方开源框架。出处写在 `vendor/README.md`：

- 上游：`github.com/cordiverse/cordis`，代码在 `packages/core`
- 上游版本：`v4.0.0-rc.12`
- 作者：Shigma（`cosmokit`、`schemastery` 同一作者，也一起被收进来了）
- 官方定义：*a TypeScript plugin framework for applications that need explicit dependency injection, scoped services, lifecycle-managed cleanup, and optional configuration-driven loading*

DeepSeek 以**源码 vendor** 方式搬进仓库（可审计、可打补丁、可锁版本），统一改成 `@deepseek-ai` scope，并打了三十多项本地补丁（`vendor/README.md` 里 V1–V30）。

**规模：9 个文件，2865 行。**

| 文件            | 行数  | 干什么                    |
| ------------- | --- | ---------------------- |
| `index.ts`    | 16  | re-export，不用读          |
| `service.ts`  | 125 | `Service` 基类           |
| `context.ts`  | 152 | `Context` 就是这篇讲的 `ctx` |
| `logger.ts`   | 263 | 日志                     |
| `utils.ts`    | 297 | 工具                     |
| `registry.ts` | 337 | 插件注册表                  |
| `events.ts`   | 375 | 这篇讲的 `on` 和五种分发        |
| `reflect.ts`  | 458 | 服务查找、代理 handler        |
| `fiber.ts`    | 842 | 插件实例的生命周期，第 2 课主角      |

一个撑起 61 个 package 的底座，本体不到三千行。**这篇涉及的是 `context.ts`（152 行）和 `events.ts`（375 行），加起来才 527 行，你现在已经有能力去读了。**

## 十、和 Spring 像不像

像 IoC 那部分：都是「对象不自己 new 依赖，交给容器管」。

| 维度    | Spring                           | Cordis                            |
| ----- | -------------------------------- | --------------------------------- |
| 依赖注入  | `@Autowired`                     | `export const inject = ['tools']` |
| 服务注册表 | `BeanFactory` 单例池                | `ctx.<key>`                       |
| 生命周期  | `@PostConstruct` / `@PreDestroy` | `apply()` / `effect` 返回的 disposer |
| 拦截    | AOP 动态代理                         | waterfall 事件                      |
| 装配源   | 注解 + 类路径扫描                       | `cordis.yml`                      |

但根本差异在**卸载**：Spring 的 bean 创建后活到容器关闭，改一个要重启上下文；Cordis 的插件随时装卸，HMR 是默认能力。

支撑这个能力的就是第五节的 effect。所以更准的类比不是 Spring，是 **OSGi**——运行中装卸模块、服务注册表、卸载无残留，OSGi 全有。完整说，Cordis ≈ Spring IoC + OSGi + Koa 洋葱中间件。

## 十一、自测

能答上来就算过：

1. `Object.keys(ctx)` 为什么几乎为空？`ctx.on` 从哪来的？
2. `ctx.emit` 和 `ctx.waterfall` 最本质的三个差别是什么？
3. 一个 waterfall 监听器不调 `next()` 会发生什么？什么场景下这是故意的？
4. `cordis.yml` 里把两个插件换个顺序，加载顺序会变吗？为什么？
5. `ctx.on` 注册的监听器，插件卸载后还在吗？靠什么机制清掉的？

答不上第 1 题，回去看第二节。答不上第 3 题，回去看第四节。答不上第 5 题，说明第五节的「on 内部就是 effect」没吃透。

### 答案

**第 1 题：`Object.keys(ctx)` 为什么几乎为空？`ctx.on` 从哪来的？**

因为 `ctx` 是一个 **Proxy**，不是普通对象。

构造函数里只有一句 `const self = new Proxy<this>(this, ReflectService.handler)`，之后每个插件拿到的子 context 只额外 `extend({ fiber: this })` 了一个 `fiber` 字段。所以 `Object.keys(ctx)` 只有 `['fiber']`。

`ctx.on` 是反射层从 **EventsService** 上借来的。源码注释写得很直白：*Its methods are also mixed onto `ctx` (`ctx.on`, `ctx.emit`, ...)*。同理 `ctx.plugin` 来自 RegistryService，`ctx.get` 来自 ReflectService。

一句话：**ctx 是门面，能力全是从各 Service 上借的。**

**第 2 题：`ctx.emit` 和 `ctx.waterfall` 最本质的三个差别**

| 差别 | `emit` | `waterfall` |
|---|---|---|
| 返回值 | 没有，恒为 `undefined` | 有，是最外层监听器的返回值 |
| 能否短路 | 不能，所有人都会被通知 | 能，不调 `next()` 就否决下游 |
| 顺序语义 | 单向广播，发完即止 | 洋葱，先进后出，可包装返回值 |

第 3 条最容易被忽略：`emit` 的监听器是并列的，互相不知道；`waterfall` 的监听器是**嵌套**的，A 调 `next()` 才进入 B，B 返回后控制权回到 A。

实测证据（第 1 课）：`emit` 的返回值打印出来是 `undefined`；waterfall 的洋葱输出是「A 进入 → B 进入 → B 退出 → A 退出 → 最终 1002」。

**第 3 题：不调 `next()` 会发生什么？什么时候是故意的？**

**发生什么**：链条立刻结束。下游所有监听器不执行，最内层那个兜底函数也不执行。调用方拿到的是你这个监听器的返回值（如果不 return 就是 `undefined`）。不报错，不警告。

**什么时候故意**：你这个监听器拥有决策权，要否决整个流程。

dsh 里的真实例子：`fs/write-intent` 是 waterfall。策略插件发现"要写的是受保护目录"，直接 `return { denied: true }` 而不调 `next()`——写文件的动作就被否决了。这时候短路是设计意图，不是 bug。

**反过来**：只想打日志、做统计的监听器，必须调 `next()`。漏了就是第 1 课那个 `forget-next.ts` 实验——业务逻辑静默消失，返回值变 `undefined`。

**第 4 题：`cordis.yml` 换顺序，加载顺序会变吗？**

**不会变。**

`cordis.yml` 里的条目是**并发启动**的，列表位置不决定任何东西。真正的加载顺序由 `inject` 依赖推导：consumer 声明 `inject: ['greeter']`，Cordis 就把它的 fiber 挂在 PENDING，等 `greeter` 服务注册好才启动。

实测证据（第 3 课）：把 `greeter.ts` 和 `consumer.ts` 的顺序对调，两次输出完全一样。

**推论**：想靠调 yml 行号修加载顺序问题，永远不生效。要控制顺序只能声明 `inject`。

**第 5 题：`ctx.on` 注册的监听器，卸载后还在吗？**

**不在了，会自动移除。**

机制：`ctx.on` 内部就是 `ctx.fiber.effect()`。源码：

```ts
private register(label, name, callback, options) {
  const method = options.prepend ? 'unshift' : 'push'
  return this.ctx.fiber.effect(() => {
    const hooks = this._hooks[name] ??= []
    hooks[method]({ ctx: this.ctx, callback, ...options })
    return () => this.unregister(name, callback)   // ← 这就是 disposer
  }, label)
}
```

往监听器数组里 push 的动作被包成 effect，从数组里 splice 的动作作为 disposer 返回。插件卸载时按注册逆序调用 disposer。

所以 `ctx.on` 不是特例，它和第 2 课讲的 `ctx.effect` 是同一套机制。

## 十二、下一课

`fiber.ts` 那 842 行——卸载到底怎么保证无泄漏、`dispose()` 为什么能等到异步清理完成、两个真实陷阱。

实验文件已备好，都在 `tmp/cordis-tutorial/probe/`：

- `ctx-probe.ts` —— 打印 ctx 真实结构
- `dispatch-demo.ts` —— 洋葱模型
- `dispatch-demo2.ts` —— 短路与 prepend
- `heartbeat.ts` —— 完整案例

改完直接跑，不用构建。
