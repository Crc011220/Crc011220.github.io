---
icon: pen-to-square
date: 2026-11-19
category:
  - Learning Records
tag:
  - Notes
---

# 00 · 读源码够用的 TypeScript 语法

> DeepSeek Harness 教程 · 前置篇
> 下一课：[01 · Cordis 插件框架](<./01-DeepSeek Harness 教程：Cordis 插件框架.md>)

仓库里几乎全是 TypeScript。如果你写 Java 或 JavaScript，大部分能猜出来，但有十来个点会反复卡住你——不是难，是没见过。

这篇按「会在源码里真的遇到」的顺序排，每个点都配仓库里的真实代码。看完再读 01、02，卡顿会少很多。

## 一、先记住一件事：类型在运行时不存在

TypeScript = JavaScript + 类型标注。**类型标注只在编译期检查，编译成 JS 后全部消失。**

```ts
function add(a: number, b: number): number {
  return a + b
}
```

编译后变成：

```js
function add(a, b) {
  return a + b
}
```

`number` 是写给编译器和 IDE 看的，运行时一点痕迹都没有。这一点决定了后面很多东西——比如 `import type` 为什么能"免费"导入，比如 `declare module` 为什么不产生任何代码。

Java 里泛型也是擦除的，同样的道理，但 TS 擦得更彻底：连类型声明本身都不存在。

## 二、模块系统：一个文件可以导出很多个东西

Java 一个文件一个 public class。TS 一个文件可以导出任意多个东西，没有"文件名必须等于类名"这种规矩。

```ts
export const name = 'hello'           // 导出一个常量
export const inject = ['tools']       // 导出另一个常量
export function apply(ctx: Context) { // 导出一个函数
  // ...
}
```

一个插件文件就是这样：把 `name`、`inject`、`Config`、`apply` 四个东西平铺导出，Cordis 加载这个文件后**按名字去取**——看到 `apply` 就调用它，看到 `inject` 就读依赖，看到 `Config` 就拿去做配置校验。没有类，没有接口实现，就是几个名字。

对比 Java：Java 靠实现 `interface Plugin` 来告诉框架"我是插件"；TS 这里靠"你导出了名叫 `apply` 的函数"，属于**鸭子类型**——长得像插件就是插件。

### import type 是什么

```ts
import type { Context } from '@deepseek-ai/cordis'
```

关键在 `type` 这个词。它表示：**我只要这个类型的信息，不要它在运行时的实现**。

因为类型会被擦除（第一节），如果只用 `Context` 做参数标注，那运行时就完全不需要这个包。所以 `import type` 编译后整行消失，不留任何 `require`。

对比：

```ts
import type { Context } from '@deepseek-ai/cordis'   // 编译后：没了
import { Service } from '@deepseek-ai/cordis'        // 编译后：真的 require 了这个包
```

区别很重要：`Context` 只是个类型（接口），`Service` 是个类（有运行时代码，能 `extends`）。**接口用 `import type`，类用普通 `import`。**

## 三、类型注解：写在名字后面的冒号

```ts
export function apply(ctx: Context, config: Config): void {
```

读法：

- `ctx: Context` —— 参数 `ctx` 的类型是 `Context`
- `config: Config` —— 参数 `config` 的类型是 `Config`
- `: void` —— 返回值是 void（不返回有意义的东西）

和 Java 相反，Java 写在前面（`void apply(Context ctx)`），TS 写在后面。

变量也能标注：

```ts
let disposalTask: void | Promise<void>
const maxTokens = cap
```

大部分时候不用写，编译器能推断出来。源码里写出来是为了表达意图或解决歧义。

### readonly、private 这些修饰符

```ts
public readonly dispose: () => Promise<void>
private _store: Dict<Impl> = Object.create(null)
```

- `readonly` —— 初始化后不能重新赋值，类似 Java 的 `final`
- `private` / `public` —— 只在编译期检查，运行时没有真正的私有（想真私有得用 `#` 前缀）

## 四、泛型：尖括号里的类型参数

```ts
Disposable<Promise<void>>
```

读法：`Disposable` 是一个类型，它接受一个类型参数，这里是 `Promise<void>`。

整句意思：**一个"清理函数"类型，调用它会返回 `Promise<void>`**——也就是你 `await` 它，就能知道清理什么时候做完。

Java 写 `Disposable<Promise<Void>>`，一样的东西，只是 TS 用 `void` 而 Java 用 `Void`。

再看仓库里一个：

```ts
export const Config: z<Config> = z.object({
  maxInlineTokens: z.number(),
})
```

- `z<Config>` —— `z` 是一个泛型类型，参数是 `Config`
- `z.object({...})` —— 调用 `z` 的 `object` 方法，传一个字面量对象进去
- 整体：把 `Config` 这个接口的运行时校验规则声明出来，编译器和运行时共用

还有：

```ts
new Promise<void>((resolve) => this._release = resolve)
```

`Promise<void>` 表示"一个最终会完成、但不产出值的异步操作"，对应 Java 的 `CompletableFuture<Void>`。

## 五、联合类型：`|` 表示"或"

Java 没有这个概念，TS 里到处都是。

```ts
let disposalTask: void | Promise<void>
```

意思是：这个变量要么是 `void`（没有值），要么是 `Promise<void>`（一个异步任务）。用之前得先判断是哪种。

```ts
const routed = exec.agent?.session.requestHeader()?.config
const provider = routed?.provider ?? exec.agent?.options.provider
```

两个符号一起看：

- `?.` **可选链**：如果前面是 `null` 或 `undefined`，整个表达式直接返回 `undefined`，不报错。等价于层层 `if (x != null)`。
- `??` **空值合并**：左边是 `null`/`undefined` 就用右边，否则用左边。类似 Java 的 `Objects.requireNonNullElse`。

区别提醒：`??` 只处理 `null`/`undefined`，`||` 还会把 `0`、`''`、`false` 当成"空"。所以配置默认值必须用 `??`，用 `||` 会把 0 吃掉。

## 六、判别联合：这个必须掌握

Cordis 的事件返回值全是这个模式，看不懂它就读不懂任何 `ctx.on` 回调。

```ts
ctx.on('tools/post-execute', async (exec, result, next) => {
  const decision = await next()
  if (decision.kind !== 'accept') return decision
  return { kind: 'accept', content: retained }
})
```

`decision` 是一个对象，其中一个字段叫 `kind`，它的值是几个固定字符串之一，每个值对应不同的字段组合：

```ts
{ kind: 'accept', content: [...] }   // 接受，可以带内容
{ kind: 'reject', reason: '...' }    // 拒绝
{ kind: 'modify', content: [...] }   // 修改
```

模式就是：**先看 `kind` 是什么，再看其他字段**。编译器会据此收窄类型——你在 `if (decision.kind === 'accept')` 里面，就只能访问 `accept` 那一支才有的字段，访问别的会编译报错。

Java 里最接近的是 `sealed interface` + `switch` 的模式匹配（Java 21），但 TS 这个更轻，不需要定义类层次，纯对象字面量就够。

**读源码技巧**：看到 `if (x.kind === ...)`、`if (mode === ...)`、`switch (x.state)`，就知道后面每个分支处理一种情况，不用去猜类型定义。

## 七、箭头函数，和"返回函数的函数"

```ts
const dispose = () => {
  clearInterval(timer)
}
```

`() => {}` 就是匿名函数，类似 Java 的 lambda：`() -> { ... }`。

带参数：

```ts
ctx.on('tools/post-execute', async (exec, result, next) => {
  // ...
})
```

`(exec, result, next) => {}` 是三个参数的匿名函数。`async` 前缀表示它是异步的（下面第八节）。

### 关键：函数可以返回函数

`ctx.effect()` 的核心就是这个：

```ts
ctx.effect(() => {
  const timer = setInterval(() => console.log('tick'), 200)
  return () => {
    clearInterval(timer)
  }
})
```

拆开看：

- 外层 `() => {...}` 是传给 `ctx.effect` 的**主体**，立即执行
- 主体里创建了 `timer`
- 主体 `return` 了**另一个函数** `() => clearInterval(timer)`
- 内层这个函数就是 **disposer**，Cordis 把它存起来，插件卸载时调用

为什么能这样写？因为内层函数**闭包**捕获了外层的 `timer` 变量。这就是 JS 闭包：函数能记住它被创建时所在作用域的变量，哪怕外层函数已经执行完了。

Java 里 lambda 捕获变量要求 effectively final，JS 没这个限制（但要注意循环里捕获会共享同一个变量）。

**一句话记忆：effect 就是"现在跑一段代码，顺便交一个清理函数出去"。**

## 八、async / await / Promise

```ts
async function bound(...) {
  const ref = await spillStore.saveText({...})
  if (ref === undefined) throw new Error('...')
  return merged
}
```

- `async` 标记函数是异步的，调用它立即返回一个 `Promise`，不等执行完
- `await` 挂起当前函数，等右边那个 `Promise` 有结果再继续
- `Promise` 类似 Java 的 `CompletableFuture`

**和 Java 最大的差别**：JS 是单线程事件循环，`await` 不会阻塞线程，只是把后续代码注册成回调。所以 `await` 期间别的代码照跑。

### 手写 Promise

源码里有这段：

```ts
while ([...this.provisions].some(impl => impl.dependents.size)) {
  await new Promise<void>((resolve) => this._release = resolve)
}
```

读法：创建一个 Promise，把它的 `resolve` 函数存到 `this._release` 上，然后 `await` 它。谁来调用 `resolve()`，这个 `await` 就继续。

这是**手动刹车**的经典写法：等别人来放行。这里等的是"所有依赖方都卸载完"。别的地方会调 `this._release?.()`——那就是放行。

### Promise.all

```ts
await Promise.all(this._disposables.clear().map(async (dispose) => {
  // ...
}))
```

`Promise.all([p1, p2, p3])` 等全部完成。这里意味着**多个清理并发执行**——就是第 2 课讲的"跨 effect 并发清理"。

## 九、生成器 `function*` 和 `yield`

这个语法 Java 没有，第一次见会懵。

```ts
function* () {
  yield disposerA
  yield disposerB
}
```

- `function*` 声明一个生成器函数
- `yield` 是"交出一个值，暂停"
- 每次调用 `.next()` 才往下走到下一个 `yield`

`ctx.effect()` 支持它，是为了**一次登记多个清理函数**：

```ts
ctx.effect(function* () {
  yield () => console.log('cleanup 1')
  yield () => console.log('cleanup 2')
})
```

Cordis 拿到生成器后循环 `.next()`，每拿到一个就收一个 disposer（源码里 `safeCollect(result.value)`）。

还有 `async function*`（异步生成器），每个 `yield` 之间可以 `await`：

```ts
ctx.effect(async function* () {
  await step1()
  yield () => rollbackStep1()
  await step2()
  yield () => rollbackStep2()
})
```

适合"分阶段做初始化，每阶段各自登记回滚"的复杂场景。

**你不用会写，但要能认出 `function*` 和 `yield` 是干什么的**，否则读 `fiber.ts` 会卡住。

## 十、类、继承、super

```ts
export class MyService extends Service {
  constructor(ctx: Context) {
    super(ctx, 'myTutorialService')
  }
}
```

这个和 Java 几乎一样：

- `class X extends Y` 继承
- `constructor` 是构造器
- `super(...)` 调父类构造器，**必须在访问 `this` 之前调用**（同 Java）

差异：

- TS 的构造器参数可以直接加访问修饰符变成字段：`constructor(public parent: Context)` —— 等于声明字段 + 赋值，一步完成。源码里全是这个写法。
- 没有 `@Override` 注解，但可以用 `override` 关键字（可选）

`super(ctx, 'myTutorialService')` 这一句就是在向 Cordis 注册服务，第二个参数是 `ctx` 上的键名。所以之后别人能用 `ctx.myTutorialService` 拿到这个实例。

## 十一、declare module：最颠覆 Java 直觉的机制

```ts
declare module '@deepseek-ai/cordis' {
  interface Context {
    counter: Counter
  }
  interface Events {
    'app/ready'(message: string): void
  }
}
```

这段代码做了一件 Java 完全做不到的事：**给别的模块里已经定义好的接口，加一个新字段**。

读法：

- `declare module 'X'` —— 打开模块 X 的类型定义
- `interface Context { counter: Counter }` —— 往原来的 `Context` 接口上合并一个 `counter` 字段
- `interface Events { ... }` —— 往事件表里合并一个新事件名

这叫**声明合并（declaration merging）**。效果是：你在自己的插件文件里加这几行，整个项目里 `ctx.counter` 就有类型提示了，`ctx.on('app/ready', ...)` 也能通过类型检查。

**关键：它不产生任何运行时代码。** 只是告诉编译器"相信我，运行时真的会有这个东西"。所以你还必须真的去注册服务和 emit 事件——类型是承诺，不是实现。

这在 Cordis 里是标准做法：装个插件，就顺带合并几个类型；卸载了，类型还在但东西没了——所以这是**编译期的便利，不是运行时的保证**。

Java 里最接近的是 Spring 的 `@Autowired` 靠反射猜类型，或者 OSGi 的服务注册表靠运行时查找。TS 这里是显式的：你写 `declare` 声明形状，写 `super(ctx, 'name')` 兑现它。

## 十二、类型守卫：`x is T` 这种返回值

```ts
function retainable(content: readonly ContentBlock[]): content is RetainableBlock[] {
  return content.every(block => block.type === 'text' || block.type === 'image')
}
```

注意返回类型不是 `boolean`，而是 `content is RetainableBlock[]`。

意思是：**这个函数返回 true 时，编译器可以把参数 `content` 的类型收窄成 `RetainableBlock[]`**。

```ts
if (!retainable(content)) return undefined
// 这之后，编译器认为 content 一定是 RetainableBlock[]
```

用处：`ContentBlock` 有很多种（text、image、tool_use...），但这个函数只处理 text 和 image。收窄之后，访问 `.text` 属性就不会报错了。

Java 没有对应语法，最接近的是 `instanceof` 之后强转。

`isNullable(x)`、`isObject(x)` 这些 Cordis 内部工具就是类型守卫。

## 十三、常量对象 vs 枚举

源码里两种都有：

```ts
// 枚举（enum）
export enum FiberState {
  PENDING,
  LOADING,
  ACTIVE,
  UNLOADING,
  DISPOSED,
  FAILED,
}
```

```ts
// as const 对象
export const Code = {
  INACTIVE_EFFECT: 'cannot create effect on inactive context',
} as const
```

区别：

- `enum` 会生成真实的运行时代码（一个对象 + 反查表），能当值用也能当类型用
- `{...} as const` 只是个普通对象，`as const` 让它变成"字面量只读"，不生成额外代码

`as const` 的意思是"把类型收窄到最具体"：不加它，`'hello'` 会被推断成 `string`；加了，就是字面量类型 `'hello'`。判别联合里全靠这个。

**为什么两种都用**：`enum` 适合状态这种固定集合；`as const` 对象适合"一组常量字符串"，轻量且不污染运行时。

## 十四、还有几个会反复见到的

| 写法 | 含义 |
|---|---|
| `x!` | 非空断言，"我保证不是 null"（编译期不检查了，运行时会炸就炸） |
| `x as T` | 类型断言，"就当它是 T"（不做运行时转换，和 Java 强转不同） |
| `'then' in effect` | `in` 运算符，判断对象有没有这个属性（不是判断值） |
| `Symbol.iterator in effect` | 判断是不是可迭代对象（能不能 `for...of`） |
| `Object.hasOwn(obj, key)` | 判断自有属性，替代 `obj.hasOwnProperty` |
| `...obj` | 展开运算符，浅拷贝所有字段 |
| `?.()` | 可选调用，函数存在才调 |
| `readonly T[]` | 只读数组，不能 push |

## 十五、速查表：读 Cordis 源码前必背的六条

1. **类型在运行时不存在**。`import type` 编译后整行消失，`declare module` 不产生代码。
2. **一个文件导出多个名字**，没有"文件名 = 类名"的约束。插件就是导出了 `apply` 的模块。
3. **`|` 是或，`?.` 是安全取值，`??` 是空值兜底**。配置默认值必须用 `??`。
4. **`if (x.kind === '...')` 是判别联合**，每个分支处理一种情况，后面字段不同。
5. **函数可以返回函数**，返回的那个函数就是 disposer。effect 的全部魔法在此。
6. **`function*` + `yield` 是生成器**，一次交出多个值。effect 用它登记多个清理。

看完这篇，再回头读 01 和 02 里的代码块，应该能逐行读懂了。还有哪段卡住，直接问。
