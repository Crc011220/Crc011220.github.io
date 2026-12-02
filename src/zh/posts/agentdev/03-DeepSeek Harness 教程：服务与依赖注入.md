---
icon: pen-to-square
date: 2026-11-23
category:
  - Learning Records
tag:
  - Notes
---

# 03 · 服务：插件之间怎么互相找到对方

> DeepSeek Harness 教程 · 第 3 课
> 上一课：[02 · Cordis 生命周期与 effect](<./02-DeepSeek Harness 教程：Cordis 生命周期与 effect.md>)
> 前置：[00 · 读源码够用的 TypeScript 语法](<./00-DeepSeek Harness 教程：TypeScript 前置语法.md>)

第 1 课讲完了事件：`ctx.on` 注册、`ctx.emit` 广播。但事件只能"通知"，不能"调用"——你没法让 `emit` 返回一个值。

那插件 A 想用插件 B 的能力怎么办？比如工具插件要执行 shell 命令，它需要拿到一个"能跑命令的东西"。

这就轮到**服务**。

## 一、问题：emit 解决不了的事

```ts
ctx.emit('shell/run', 'ls -la')     // 通知出去了，但返回值是 undefined
```

实跑验证过（第 1 课）：

```
[emit] 返回值 = undefined
```

广播是单向的。想让别人算个东西给你，你需要的是一个**能被调用的对象**。

服务就是这个：一个挂在 `ctx.<name>` 上、有方法、能返回值的实例。

## 二、提供服务：Service 基类

新建 `greeter.ts`：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    greeter: GreeterService
  }
}

export class GreeterService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'greeter')
  }

  greet(who: string) {
    return `Hello, ${who}!`
  }
}

export const name = 'greeter'

export function apply(ctx: Context) {
  ctx.plugin(GreeterService)
}
```

### 这段代码干了三件事

**① `super(ctx, 'greeter')` —— 运行时注册**

源码（`service.ts`）：

```ts
constructor(protected ctx: Context, name: string) {
  ...
  self.ctx.reflect.provide(name, self, this[symbols.check])
  return self
}
```

基类构造器里就调了 `ctx.reflect.provide(name, this)`。所以**只要 `new` 出来，服务立刻注册好了**——不需要额外的 `register` 调用。

而且 `provide` 内部是 effect，所以服务注册也是可撤销的：提供方卸载，服务自动消失。

**② `declare module` —— 编译时补类型**

```ts
declare module '@deepseek-ai/cordis' {
  interface Context {
    greeter: GreeterService
  }
}
```

它把 `greeter` 这个字段合并进 `Context` 接口，于是全项目里 `ctx.greeter` 都有类型提示和自动补全。

**它不产生任何运行时代码。** 没有这几行，服务在运行时照样工作，只是 `ctx.greeter` 会报"属性不存在"。

这就是第 00 篇讲的「类型是承诺，不是实现」——`declare` 声明形状，`super(ctx, 'greeter')` 兑现它。**两个都要写，少一个就瘸。**

**③ `ctx.plugin(GreeterService)` —— 把类当插件挂载**

`Service` 子类本身就是插件（第 1 课讲的第三种形态）。所以挂它和挂函数插件没区别。

为什么不在 `apply` 里直接 `new GreeterService(ctx)`？因为 `ctx.plugin()` 会为它建独立的 fiber，卸载、依赖、配置都好管。直接 new 出来的是裸对象，不受生命周期管理。

### 调用方看到的是什么

```ts
ctx.greeter.greet('world')     // 'Hello, world!'
```

就这么简单。但**背后的查找过程不简单**：`ctx` 是 Proxy（第 1 课讲的），读 `.greeter` 时反射层去服务表里找，找到返回实例。

所以调用方**完全不知道** `GreeterService` 这个类存在，也没 import 它。它只知道"有个叫 greeter 的服务，有个 greet 方法"。

## 三、消费服务：inject

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'consumer'
export const inject = ['greeter']

export function apply(ctx: Context) {
  console.log(ctx.greeter.greet('world'))
}
```

`inject = ['greeter']` 的意思是：**等 `greeter` 服务就绪了再启动我。**

Cordis 会把插件挂在 PENDING 状态，直到列出的服务全部存在。所以进到 `apply` 里，`ctx.greeter` 一定有值。

### 验证：yml 顺序完全不影响

`cordis.yml`：

```yaml
- name: './greeter.ts'
- name: './consumer.ts'
```

实跑：

```
[consumer] 拿到服务了: Hello, world!
```

把两行顺序对调：

```yaml
- name: './consumer.ts'
- name: './greeter.ts'
```

实跑：

```
[consumer] 拿到服务了: Hello, world!
```

**一模一样。** 这就是第 1 课说的"yml 行数不影响加载顺序"的实证——顺序由依赖推导，不看文件。

对比 Spring：`@DependsOn` 要手动指定，或者靠构造器注入隐式保证。Cordis 是同一个思路（声明式），但序列完全由依赖图算，不需要你操心。

## 四、没有 inject 会怎样：竞态

这是新手最容易踩的坑。看这段代码：

```ts
export const name = 'optional'

export function apply(ctx: Context) {
  const greeter = ctx.get('greeter')
  console.log('[optional] ctx.get() 结果:', greeter ? greeter.greet('maybe') : 'no greeter available')
}
```

**不声明 `inject`，直接用 `ctx.get()`。** 配上有 greeter 的 yml 跑，实跑输出：

```
[optional] ctx.get() 结果: no greeter available
```

明明 provider 在 yml 里，为什么拿不到？

改成延迟查询就真相大白：

```ts
export function apply(ctx: Context) {
  console.log('[optional2] apply 同步执行，此刻 ctx.get("greeter") =', ctx.get('greeter'))
  setTimeout(() => {
    const g = ctx.get('greeter')
    console.log('[optional2] 100ms 后再查，ctx.get("greeter") =', g ? g.greet('later') : 'still null')
    process.exit(0)
  }, 100)
}
```

实跑：

```
[optional2] apply 同步执行，此刻 ctx.get("greeter") = undefined
[optional2] 100ms 后再查，ctx.get("greeter") = Hello, later!
```

**同一份代码、同一个 provider，只因查询时机不同，结果从 `undefined` 变成有值。**

结论：

| 方式 | 含义 | 保证 |
|---|---|---|
| `export const inject = ['greeter']` | 声明硬依赖 | **Cordis 保证启动时一定就绪** |
| `ctx.get('greeter')` | 运行时查一下 | **没有任何保证**，可能还没加载 |

`inject` 是**时机保证**，`ctx.get` 是**运行时查询**。两者不冲突，可以同时用。

### 什么时候该用 ctx.get

只有一种情况：**可选依赖**。功能缺了插件也能跑。

官方文档的写法：

```ts
export function apply(ctx: Context) {
  const greeter = ctx.get('greeter')
  console.log(greeter?.greet('maybe') ?? 'no greeter available')
}
```

注意 `?.` 和 `??`——拿不到就降级，不崩。

dsh 里大量这种写法。比如 `packages/shell/tool-bash/src/index.ts`：

```ts
let foregroundOnly = ctx.get('jobs') === undefined
  ? ctx.tools.register(bashTool(undefined))
  : undefined
```

`jobs` 服务在就注册带后台任务的工具，不在就注册个简版。**同一份代码适配两种部署形态。**

## 五、缺依赖会静默卡住

把 provider 从 yml 里删掉，只留 consumer：

```yaml
- name: './consumer.ts'
```

实跑：

```
（没有任何输出）
[退出码 0]
```

**什么都不打印，不报错，退出码还是 0。**

consumer 停在 PENDING 状态，`apply` 从来没被调用过。因为 PENDING 的 fiber 不会让 Node 的事件循环保持活跃，所以进程直接静默退出了。

这是排查插件问题时的第一嫌疑：**"我写了插件但没输出" → 九成是缺依赖或者服务名拼错了。**

诊断方法（第 6 课会讲 HMR 面板）：

```ts
console.log(ctx.fiber.state)   // 1 = LOADING, 0 = PENDING
```

源码里 `FiberState` 枚举：

```ts
export enum FiberState { PENDING, LOADING, ACTIVE, UNLOADING, DISPOSED, FAILED }
```

`PENDING = 0`。所以打印出来是 0，就是卡在等依赖。

## 六、依赖是持续的，不是启动时检查一次

这点最容易被误解。`inject` 不是"启动时看一眼有就放行"，而是**全程跟踪**。

源码（`fiber.ts`）：

```ts
_refresh() {
  let epoch = `${this._revision}`
  for (const name of Object.keys(this.inject)) {
    const impl = this._store[name]
    if (!impl) {
      epoch = INACTIVE          // ← 任一依赖缺失，整个 epoch 失效
      break
    }
    epoch += ':' + impl.uid     // ← 注意：把依赖实例的 uid 也拼进去
  }
  this._setEpoch(epoch)
}
```

`epoch` 是一个字符串签名，由「自己的 revision + 每个依赖实例的 uid」拼成。

- 缺依赖 → `epoch = INACTIVE` → 状态回 PENDING
- 依赖的实例换了（uid 变了）→ epoch 也变 → 触发重新加载

**所以依赖消失时，消费方会自动卸载；依赖恢复时，自动重新加载。** 这不是特例，是 epoch 签名变化的自然结果。

### 实跑验证

做一个会自杀的 provider：

```ts
export function apply(ctx: Context) {
  ctx.plugin(GreeterService)
  ctx.effect(() => {
    console.log('[greeter] 服务已上线')
    const t = setTimeout(() => {
      console.log('[greeter] 2 秒到，主动卸载自己')
      ctx.fiber.dispose()
    }, 2000)
    return () => console.log('[greeter] 服务已下线')
  })
}
```

consumer 加个卸载日志：

```ts
export const inject = ['greeter']

export function apply(ctx: Context) {
  console.log('[consumer] 加载，greeter 可用:', ctx.greeter.greet('world'))
  ctx.effect(() => {
    return () => console.log('[consumer] 依赖消失，我跟着卸载了')
  })
}
```

实跑：

```
[greeter] 服务已上线
[consumer] 加载，greeter 可用: Hello, world!
[greeter] 2 秒到，主动卸载自己
[greeter] 服务已下线
[consumer] 依赖消失，我跟着卸载了
[进程结束]
```

**consumer 一个字的代码没改，服务一没它就自己卸载了。**

### 这个机制的意义

这是 dsh 能做到「热替换实现」的底层支撑。

`dsh-bash-local` 卸载、换成 `dsh-bash-sandbox`，所有 `inject: ['shell']` 的插件会**自动重启**并使用新实现。消费方代码一行都不用动，甚至不知道提供方换了。

Spring 做不到这个——换实现要重启上下文。

## 七、服务的三个角色：seam

dsh 文档里有个专门词叫 **seam（接缝）**，定义是：

> 一种包含三种角色的可替换能力：**Service Definition**（拥有 `ctx.<key>` 的服务定义）、一个或多个 **Service Provider**、一个或多个注入该服务的 **Consumer**。

以 `packages/shell/` 为例，仓库里是这么分的：

| 角色 | 包 | 干什么 |
|---|---|---|
| Service Definition | `dsh-shell` | `super(ctx, 'shell')`，定义抽象能力和类型 |
| Provider | `dsh-bash-local` | 本机 bash 实现 |
| Provider | `dsh-bash-sandbox` | 沙箱里的 bash 实现 |
| Consumer | `dsh-tool-bash` | 注册 bash 工具给模型用 |

消费方的声明（`packages/shell/tool-bash/src/index.ts` 第 36 行）：

```ts
export const inject = ['tools', 'shell', 'systemPrompt', 'shellEnv', 'workingDirectory']
```

五个依赖，全是名字，没有一个 import。所以换成沙箱实现，这个文件不用改。

**这就是「依赖名字而不是依赖实现」的全部价值。** 说起来是句废话，做到需要框架支撑——Cordis 用 `ctx.<key>` + `inject` 提供了。

## 八、命名规范：扁平命名空间

官方文档警告：

> 每个应用中的服务名称共用一个扁平命名空间。请为自有服务添加有辨识度的前缀或命名空间（harness 已占用 `tools` 和 `llm` 等普通名称）

意思是：**没有命名空间隔离，所有服务名在一个池子里。** 你写个叫 `fs` 的服务，可能和 harness 内置的撞。

所以自建服务要加前缀：

```ts
super(ctx, 'myapp-cache')     // 好
super(ctx, 'cache')           // 危险，可能撞
```

harness 已占用的常见名字：`tools`、`llm`、`agents`、`agentLoop`、`sessions`、`systemPrompt`、`shell`、`fs`、`spillStore`。

## 九、本课涉及的 TypeScript 语法

都是 `00` 篇讲过的，这里对上号：

| 写法 | 在这课里的作用 |
|---|---|
| `declare module '@deepseek-ai/cordis' { interface Context {...} }` | 把 `greeter` 合并进 `Context` 接口，只影响类型，不生成代码 |
| `export class GreeterService extends Service` | `Service` 是抽象类，`extends` 继承，构造器里 `super(ctx, name)` 注册 |
| `constructor(protected ctx: Context, name: string)` | 构造器参数加 `protected` = 声明字段 + 赋值，一步完成 |
| `protected ctx` 是什么意思 | `protected` 只能在类内部和子类访问，同 Java |
| `static readonly init: unique symbol` | `unique symbol` 是只存在于类型系统的唯一标识，用于元编程 |
| `declare [symbols.metadata]: T` | `declare` 字段没有实现，只有类型。叫「幻影类型」，只用于类型推导 |
| `static [Symbol.hasInstance](instance)` | 自定义 `instanceof` 行为。Cordis 用它让跨副本的 `Service` 判断也能成立 |

最后一个值得多说一句。`Service` 里重写了 `Symbol.hasInstance`：

```ts
static [Symbol.hasInstance](instance: any) {
  if (!instance) return false
  let constructor = instance.constructor
  while (constructor) {
    constructor = constructor.prototype?.constructor
    if (constructor === this) return true
    constructor &&= Object.getPrototypeOf(constructor)
  }
  return false
}
```

因为同一个 `Service` 类可能在进程里存在多份（不同包各自装了 cordis），默认的 `instanceof` 会判 false。这里改成沿原型链找构造器，绕过副本问题。

**普通插件作者用不到，但读源码看到 `Symbol.hasInstance` 时别懵——它只是在自定义 `instanceof`。**

## 十、自测

1. `super(ctx, 'greeter')` 和 `declare module` 各负责什么？只写一个会怎样？
2. 为什么 `cordis.yml` 里换个顺序，consumer 照样能拿到服务？
3. `ctx.get('x')` 返回 `undefined`，可能是哪两种原因？怎么区分？
4. provider 卸载后，inject 了它的 consumer 会怎样？靠什么机制？
5. 为什么自建服务名要加前缀？

答不上第 3 题，回第四节和第五节。答不上第 4 题，说明第六节的 `epoch` 机制没看懂。

### 答案

**第 1 题：`super(ctx, 'greeter')` 和 `declare module` 各负责什么？**

**`super(ctx, 'greeter')` 负责运行时**：`Service` 基类构造器里调了 `ctx.reflect.provide(name, self, check)`，服务立刻注册到 `ctx.greeter`。而且 `provide` 本身是 effect，提供方卸载时服务自动撤销。

**`declare module` 负责编译时**：把 `greeter` 字段合并进 `Context` 接口，让 `ctx.greeter` 有类型提示。**它不产生任何运行时代码。**

只写一个的后果：

| 只写了 | 结果 |
|---|---|
| 只写 `super` | 运行时正常，`ctx.greeter` 能拿到，但所有消费方都报"属性不存在" |
| 只写 `declare` | 类型检查通过，运行时报错——服务根本不存在 |

**两个都要写。** 一个声明形状，一个兑现它。

**第 2 题：为什么换顺序 consumer 也能拿到服务？**

因为 yml 条目是**并发启动**的，加载顺序由 `inject` 依赖推导，不看文件位置。

consumer 声明了 `inject = ['greeter']`，Cordis 建了它的 fiber 但不启动 `apply`，状态停在 PENDING。等 `greeter` 服务注册好，fiber 的 `epoch` 从 INACTIVE 变成有效值，才触发 `_reload()` → LOADING → ACTIVE → 调 `apply`。

实测（第 3 课）：两种顺序的输出完全一样，都是 `[consumer] 拿到服务了: Hello, world!`。

**第 3 题：`ctx.get('x')` 返回 `undefined` 的两种原因**

**原因一：provider 压根没加载。** yml 里没挂它，或者拼错了名字。

**原因二：provider 在，但还没就绪。** yml 条目并发启动，你查的时候它可能刚建好 fiber 还没注册完服务。

**怎么区分**：延迟一下再查。

实测（第 3 课）：

```
[optional2] apply 同步执行，此刻 ctx.get("greeter") = undefined
[optional2] 100ms 后再查，ctx.get("greeter") = Hello, later!
```

同一份代码、同一个 provider，只差查询时机。**100ms 后能拿到 → 原因二；还是 undefined → 原因一。**

**根因**：`ctx.get` 是运行时查询，没有任何时机保证。想要保证就必须声明 `inject`——那才是框架级的"等我就绪"承诺。

dsh 里 `ctx.get` 只用于可选依赖，配合 `?.` 和 `??` 降级。

**第 4 题：provider 卸载后 consumer 会怎样？**

**自动跟着卸载。** provider 恢复后又会自动重新加载。

机制是 `fiber.ts` 的 `_refresh()`：

```ts
_refresh() {
  let epoch = `${this._revision}`
  for (const name of Object.keys(this.inject)) {
    const impl = this._store[name]
    if (!impl) { epoch = INACTIVE; break }     // 依赖没了 → 失效
    epoch += ':' + impl.uid                     // 依赖实例变了 → 签名也变
  }
  this._setEpoch(epoch)
}
```

`epoch` 是「自己 revision + 每个依赖实例的 uid」拼出的字符串签名。依赖消失 → `epoch = INACTIVE` → 状态回 PENDING；依赖换实例 → uid 变 → 签名变 → 重新加载。

实测输出：

```
[greeter] 服务已上线
[consumer] 加载，greeter 可用: Hello, world!
[greeter] 2 秒到，主动卸载自己
[greeter] 服务已下线
[consumer] 依赖消失，我跟着卸载了
```

consumer 一个字的代码没改。

**这就是 dsh 能热替换实现的底层机制**——`dsh-bash-local` 换成 `dsh-bash-sandbox`，所有 `inject: ['shell']` 的插件自动重启用新实现。

**第 5 题：为什么自建服务名要加前缀？**

因为**服务名是扁平命名空间，没有隔离**。

所有服务名在一个池子里。官方文档明确警告 harness 已占用 `tools`、`llm` 这类普通名词。

不加前缀的后果：你的 `cache` 和别人的 `cache` 是同一个名字，后注册的覆盖先注册的，而且**没有报错**。消费方拿到的可能是别人的实现，行为诡异，还极难排查。

**规则**：自建服务加项目前缀，`myapp-cache` 而不是 `cache`。

harness 已占用的常见名字：`tools`、`llm`、`agents`、`agentLoop`、`sessions`、`systemPrompt`、`shell`、`fs`、`spillStore`。

## 十一、下一课

第 4 课讲事件——第 1 课只是把 `ctx.on` 当"注册监听器"用了，还没讲**事件类型怎么声明**、`waterfall` 在真实流程里怎么用、以及 agent loop 的完整链路。

实验文件：`tmp/cordis-tutorial/probe/svc/`

- `greeter.ts` —— 提供服务
- `consumer.ts` —— inject 消费
- `optional.ts` / `optional2.ts` —— `ctx.get` 的竞态
- `greeter2.ts` / `consumer2.ts` —— 依赖消失时自动卸载
