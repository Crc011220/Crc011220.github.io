---
icon: pen-to-square
date: 2026-11-23
category:
  - Learning Records
tag:
  - Notes
---

# 04 · 事件：插件之间怎么互相通知

> DeepSeek Harness 教程 · 第 4 课
> 上一课：[03 · 服务：插件之间怎么互相找到对方](<./03-DeepSeek Harness 教程：服务与依赖注入.md>)
> 前置：[00 · 读源码够用的 TypeScript 语法](<./00-DeepSeek Harness 教程：TypeScript 前置语法.md>)

第 3 课讲完了服务——插件 A 能调插件 B 的方法。那为什么还需要事件？

因为有一类需求服务解决不了：**我不想知道谁在听，我只想喊一声。**

## 一、服务和事件的分工

先看区别，这条分界线决定了你写代码时选哪个。

| | 服务 | 事件 |
|---|---|---|
| 谁找谁 | 我主动找服务要结果 | 我喊一声，谁在听我不管 |
| 有没有返回值 | 有 | `emit` 没有 |
| 对方必须存在吗 | 是，否则我卡在 PENDING | 否，没人听也无所谓 |
| 一对几 | 一对一 | 一对多，一个事件可以几十个监听器 |

判断法就一句：**你需要返回值吗？**

- 要 → 服务。比如"读这个文件的内容"
- 不要 → 事件。比如"我刚写了一个文件"、"这一轮结束了"、"有个工具刚跑完"

第二种需求的本质是：**我做了件事，至于谁关心、关心了要干什么，不该由我操心。**

## 二、给事件加类型

第 1 课我们直接用了 `ctx.on('demo/notice', ...)`，字符串裸写，没有任何声明。能跑，但生产代码不能这样——拼错一个字母，没有任何提示。

事件的类型声明和服务一样，也是声明合并：

```ts
declare module '@deepseek-ai/cordis' {
  interface Events {
    'stats/report'(name: string, count: number): void
  }
}
```

`interface Events` 就是事件签名表。这一行的读法：

- `'stats/report'` —— 事件名，用引号包起来是因为它带斜杠，不是合法标识符
- `(name: string, count: number): void` —— 监听器的参数类型和返回值类型

写完这行之后，`ctx.on('stats/report', cb)` 里的 `cb` 参数就自动有类型了，`ctx.emit('stats/report', ...)` 传错参数也会报错。

**命名约定**：`namespace/action`。dsh 里全是这个格式——`agent/created`、`tools/post-execute`、`fs/write-intent`。因为事件名是**扁平命名空间**（和服务一样，没有隔离），前缀就是唯一的区分手段。

## 三、完整的跨插件通信

一个插件负责计数并广播，另一个插件负责监听打印。

`stats.ts`：

```ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    stats: StatsService
  }
  interface Events {
    'stats/report'(name: string, count: number): void
  }
}

export class StatsService extends Service {
  private counts = new Map<string, number>()

  constructor(ctx: Context) {
    super(ctx, 'stats')
  }

  bump(name: string) {
    const next = (this.counts.get(name) ?? 0) + 1
    this.counts.set(name, next)
    this.ctx.emit('stats/report', name, next)     // 广播
  }
}

export const name = 'stats'

export function apply(ctx: Context) {
  ctx.plugin(StatsService)
}
```

`reporter.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from './stats.ts'

export const name = 'reporter'
export const inject = ['stats']

export function apply(ctx: Context) {
  ctx.on('stats/report', (name, count) => {
    console.log(`[stats] ${name} -> ${count}`)
  })
  ctx.stats.bump('tool_call')
  ctx.stats.bump('tool_call')
  ctx.stats.bump('prompt')
}
```

实跑输出：

```
[stats] tool_call -> 1
[stats] tool_call -> 2
[stats] prompt -> 1
```

三个细节值得注意：

**① `import type {} from './stats.ts'` 这个怪写法**

导入一个空的东西？它的作用是**让 TypeScript 看到那个文件的声明合并**。

类型声明是文件级的，`stats.ts` 里写了 `interface Events { 'stats/report': ... }`，但 `reporter.ts` 不知道。这行空导入就是为了把类型拉进来。它在运行时不产生任何代码（`import type` 会被擦除）。

**② 一个类可以同时声明 `Context` 和 `Events`**

`StatsService` 既提供服务（`ctx.stats`），又发事件（`stats/report`）。两者不冲突——服务是"来找我"，事件是"我告诉你"。

**③ 生产方不 `inject` 消费方**

`stats.ts` 完全不知道 `reporter.ts` 存在。反过来 `reporter.ts` 也不 import `StatsService` 类，只 `inject: ['stats']` 这个**名字**。

这就是事件的核心价值：**生产和消费解耦**。加十个监听器，`stats.ts` 一行都不用改。

## 四、五种分发模式，什么时候用哪种

第 1 课跑过实验，这里补"选择依据"。

先看 dsh 的真实分布（`docs/event-producer-consumer.zh.md` 里 111 个事件）：

| 模式 | 数量 | 占比 |
|---|---|---|
| `emit` | 66 | 59% |
| `waterfall` | 22 | 20% |
| `parallel` | 9 | 8% |
| `serial` | 2 | 2% |
| `bail` | 1 | 1% |

**六成事件就是 `emit`**——说一声就完事，不要返回值，不等异步。这也印证了第一节的判断法：大部分"通知"场景确实不需要返回值。

`waterfall` 只有 20%，但**全是关键决策点**（后面第六节会看到）。

选择依据：

| 需求 | 用哪个 |
|---|---|
| 通知一下，不关心结果 | `emit` |
| 要改流程、要拦截、要决策 | `waterfall` |
| 通知所有人并等全部完成 | `parallel` |
| 按顺序一个个处理，有人答就停 | `serial` / `bail` |

`serial` 和 `bail` 只差一个：`serial` 会 `await` 每个监听器，`bail` 是同步版本。用 `serial` 更安全。

## 五、waterfall 的真正用途：可被拦截的决策

这是本课的重点。

waterfall 不是为了"按顺序执行"——那是 serial 干的。waterfall 是为了让**任何一个监听器都能否决整个流程**。

官方例子，两个监听器：

```ts
declare module '@deepseek-ai/cordis' {
  interface Events {
    'demo/transform'(input: string, next: () => Promise<string>): Promise<string>
  }
}

export function apply(ctx: Context) {
  // 监听器 1：在下游结果外面包一层
  ctx.on('demo/transform', async (input, next) => {
    const downstream = await next()
    return downstream.toUpperCase()
  })

  // 监听器 2：拥有决策权时直接短路
  ctx.on('demo/transform', async (input, next) => {
    if (input.includes('blocked')) return '** blocked **'
    return next()
  })

  void (async () => {
    console.log(await ctx.waterfall('demo/transform', 'hello', async () => 'hello'))
    console.log(await ctx.waterfall('demo/transform', 'blocked words', async () => 'blocked words'))
  })()
}
```

实跑输出：

```
HELLO
** BLOCKED **
```

逐行拆第二行是怎么来的：

1. 监听器 1 先进，调 `await next()` → 交给监听器 2
2. 监听器 2 看到输入含 `blocked`，**不调 next，直接 return** → 链条到此为止
3. 最内层那个 `async () => 'blocked words'` **从未执行**
4. 控制权回到监听器 1，拿到 `'** blocked **'`，转大写返回

`** BLOCKED **` 里的大写是监听器 1 干的，`blocked` 的判断是监听器 2 干的，最初那段默认逻辑压根没跑。

这就是「否决」（veto）：**拥有决策权的监听器可以不调 next 直接返回，下游全部作废。**

### 纪律：观察者必须调 next

这条必须背下来。看反例：

```ts
export function apply(ctx: Context) {
  // 错误示范：日志监听器忘了 return next()
  ctx.on('demo/op', (input, next) => {
    console.log('  [日志监听器] 看到输入:', input, '（这里忘了写 return next()）')
  })

  // 业务监听器，本该处理请求
  ctx.on('demo/op', async (input, next) => {
    console.log('  [业务监听器] 我本该处理这个请求')
    return next()
  })

  void (async () => {
    const r = await ctx.waterfall('demo/op', 'hi', async () => {
      console.log('  [最内层默认逻辑]')
      return '默认结果'
    })
    console.log('  最终返回值:', r)
  })()
}
```

实跑输出：

```
  [日志监听器] 看到输入: hi （这里忘了写 return next()）
  最终返回值: undefined
```

**业务监听器和最内层逻辑一个字都没打印，返回值是 `undefined`。**

一个只想打日志的监听器，因为漏了一个 `return next()`，把整条链路吞干净了。而且不报错、不警告——业务逻辑静默消失。

所以规则是：

| 你想干什么 | 怎么写 |
|---|---|
| 只观察、只记日志、只标注 | 必须调 `next()`，并且把它的返回值返回出去 |
| 要否决、要替换结果 | 不调 `next()`，直接 return |

**这是 dsh 仓库的常设规则**，`docs/cordis-primer.zh.md` 里专门写了一节。

## 六、真实案例：工具执行流水线

现在看 waterfall 在 dsh 里到底用在哪。

模型要执行一个工具（比如读文件），中间会经过三层 waterfall：

```mermaid
flowchart TD
    toolCall["tool/call 事件<br/>（已落日志）"]
    preExec["tools/pre-execute waterfall<br/>权限、沙箱、钩子"]
    guard["单调守卫<br/>deny 或弃权"]
    approval["ctx.approval<br/>一次性询问用户"]
    execute["tools/execute waterfall<br/>超时、重试、指标"]
    toolBody["工具自己的 execute()"]
    postExec["tools/post-execute waterfall<br/>接受、阻止、替换、加内容"]
    resultEvt["tools/result 通知<br/>结果已冻结"]
    toolCall --> preExec
    preExec -->|allow| guard
    preExec -->|ask| approval
    preExec -->|deny| toolBody
    approval -->|允许一次| guard
    approval -->|拒绝| toolBody
    guard -->|allow| execute
    guard -->|deny| toolBody
    execute --> toolBody
    toolBody --> postExec
    postExec --> resultEvt
```

三个 waterfall，各管一段：

| 事件 | 什么时候 | 能干什么 |
|---|---|---|
| `tools/pre-execute` | 工具还没跑 | 允许 / 拒绝 / 要求审批 |
| `tools/execute` | 工具正在跑 | 包在外面做超时、重试、计时 |
| `tools/post-execute` | 工具跑完了 | 接受、阻止、替换结果、追加上下文 |

注意 `tools/execute` 的位置——它在工具 `execute()` 的**外面**。所以你可以在这里加超时：

```
进入 execute waterfall
  → 你的监听器：启动一个 30 秒超时
    → 调用 next() 让工具真正跑
    → 工具返回
  → 你的监听器：取消超时，返回结果
```

工具本身完全不知道有超时这回事。**这就是"环绕中间件"的意义：不修改被包裹的代码，在外面加行为。**

第 1 课提到的 `spill-policy` 就在 `tools/post-execute` 上，用 `prepend: true` 抢在最前面，把超长结果换成地址。

## 七、事件的三个域

dsh 的事件不是一锅粥，分三个域（`docs/architecture.zh.md`）：

| 域 | 例子 | 特点 | 什么时候用 |
|---|---|---|---|
| **会话事件** | `tool/call`、`tool/result`、`user/message` | 追加到会话日志的**持久事实** | 这个事实重载后还要存在 |
| **Agent 事件** | `agent/pre-step`、`agent/created`、`agent/status` | 携带活跃 Agent 的**实时**状态 | 要观察或拦截进行中的工作 |
| **能力事件** | `fs/write-intent`、`tools/*` | 给某个能力接缝附加策略 | 不想产生循环依赖，又要插手 |

判断标准一句话：**这个事实重载后还要存在吗？**

- 要 → 会话事件。它会被写进日志，重新加载会话后还在，模型能看到
- 不要，只是当下这一下的状态 → agent 事件。进程内实时，重启就没
- 要插手某个能力但不想 import 它的实现 → 能力事件

举个具体的：`fs/write-intent` 是能力事件。工具要写文件时先发这个事件，`fs-observation-policy` 和 `workspace-changes` 监听它。这样"写文件"这个能力不用知道有谁在观察它，观察者也不用 import 工具。

## 八、事件 vs 服务，最后的判断法

官方文档（`docs/cordis-primer.zh.md`）给的原话：

> 将行为封装为插件：工具流水线事件属于 `ctx.tools`，模型流式输出属于 `ctx.llm`，实时 agent 协调属于 `ctx.agents`。**拦截和策略优先使用事件；直接能力调用优先使用服务方法。**

翻译成人话：

| 你想干的事 | 用什么 |
|---|---|
| 在别人流程上插一手（检查、改写、否决） | 事件（`ctx.on`） |
| 真正调用一个能力干活（读文件、调模型） | 服务（`ctx.get('fs')`） |

举个容易混的例子：你要做一个"禁止写特定目录"的策略。

- **错**：写个包装器，把 `ctx.fs` 换掉，在里面判断
- **对**：`ctx.on('fs/write-intent', ...)`，判断是禁止目录就短路

因为 `ctx.fs` 可能被别的策略也包装，包几层就打架了。事件是扁平的、可叠加的。

## 九、本课涉及的 TypeScript 语法

| 写法 | 含义 |
|---|---|
| `interface Events { 'stats/report'(name: string, count: number): void }` | 接口里的方法签名。用引号是因为事件名带 `/`，不是合法标识符 |
| `import type {} from './stats.ts'` | 空导入，只为引入类型声明。运行时完全消失 |
| `(input: string, next: () => Promise<string>): Promise<string>` | 监听器的完整签名：两个参数，返回 Promise |
| `next: () => Promise<string>` | 参数 `next` 是个**函数**，调用它返回 `Promise<string>` |
| `void (async () => {...})()` | 立即执行的异步函数。`void` 表示"我知道它返回 Promise，我不关心" |

最后一个需要解释。为什么不直接 `(async () => {...})()`？因为那样 ESLint 会警告"你有个未处理的 Promise"。前面加 `void` 是明确表示"故意的，别管"。

这是插件里跑异步逻辑的常用写法——`apply` 本身可以是同步的，里面启动一段异步任务。

## 十、自测

1. 什么情况下必须用事件而不能用服务？举一个 dsh 里的真实例子
2. `declare module` 里的 `interface Events` 是干什么的？不写会怎样？
3. 一个 waterfall 监听器只想打日志，漏写了 `return next()`，后果是什么？
4. `tools/execute` 为什么能实现超时？它和工具本身的 `execute()` 是什么关系？
5. dsh 的三个事件域怎么区分？`tool/result` 属于哪个？

答不上第 3 题，回去看第五节的实跑反例——那个 `undefined` 就是后果。

### 答案

**第 1 题：什么时候必须用事件，不能用服务？**

**判据**：你不需要返回值，而且不希望生产方知道谁在消费。

两个条件同时成立就必须用事件。如果只需要"通知"，服务是错的——服务要求对方存在（否则你卡 PENDING），还得知道对方叫什么、有什么方法。

dsh 里的真实例子：

| 事件 | 为什么不能用服务 |
|---|---|
| `tool/result` | 结果已经冻结了，谁想观察谁观察，工具不该知道有谁在看 |
| `agent/created` | 一个 agent 创建后，14 个插件各自初始化，agent 不该持有这 14 个引用 |
| `fs/write-intent` | 写文件的工具不该 import 权限策略，否则双向依赖 |

第三个最能说明问题：如果 `tool-fs` 直接 import 权限策略去检查，那策略想换实现就得改工具代码。用事件，工具只管喊"我要写了"，策略自己决定插不插手。

**第 2 题：`interface Events` 是干什么的？不写会怎样？**

它是**事件签名表**：

```ts
declare module '@deepseek-ai/cordis' {
  interface Events {
    'stats/report'(name: string, count: number): void
  }
}
```

声明了：事件名叫 `stats/report`，监听器收到 `(name: string, count: number)`，返回 `void`。

写完这行，`ctx.on('stats/report', cb)` 里 `cb` 的参数自动有类型，`ctx.emit('stats/report', ...)` 传错参数编译报错。

**不写也能跑**，因为运行时只看字符串。但你会失去：

- 事件名拼写检查（`'stats/repot'` 照样能 emit，永远没人收到）
- 参数类型检查
- IDE 补全

**和服务一样：类型是承诺，不是实现。** `declare` 声明，`ctx.emit` 兑现。

**第 3 题：漏写 `return next()` 的后果**

**下游全部消失，而且不报错。**

实测（第 4 课的 `forget-next.ts`）：

```
  [日志监听器] 看到输入: hi （这里忘了写 return next()）
  最终返回值: undefined
```

业务监听器一个字没打印，最内层默认逻辑一个字没打印，返回值是 `undefined`。

原因：`next()` 是继续往下走的唯一通道。不调它，`dispatch()` 就不会取下一个 callback。

**而且没有任何警告。** 一个只想打日志的监听器能把整条链路吞干净。

**纪律**：

| 意图 | 正确写法 |
|---|---|
| 只观察 | `return next()` 或 `await next()` 后再 return |
| 要否决 | 不调 `next()`，直接 return 你的决定 |

注意第一种不能只写 `next()` 不 return——那样你返回的是 `undefined`，调用方拿到空值，跟短路一样糟。

**第 4 题：`tools/execute` 为什么能实现超时？**

因为它**环绕在工具 `execute()` 外面**，是中间件，不是回调。

执行顺序：

```
进入 tools/execute waterfall
  → 你的监听器：启动 30 秒超时
    → 调 next()，工具真正开始跑
    → 工具返回结果
  → 你的监听器：取消超时，返回结果
```

工具本身**完全不知道有超时这回事**。它只是一个被 `next()` 包住的函数。

这就是「环绕中间件」的意义：不修改被包裹的代码，从外面加行为。`tools/pre-execute` 和 `tools/post-execute` 做不到这点——它们分别在工具**之前**和**之后**，不在外面。

三个 waterfall 的分工：

| 事件 | 位置 | 能干什么 |
|---|---|---|
| `tools/pre-execute` | 工具之前 | 允许 / 拒绝 / 要求审批 |
| `tools/execute` | 包在外面 | 超时、重试、计时、指标 |
| `tools/post-execute` | 工具之后 | 接受、阻止、替换结果 |

**第 5 题：三个事件域怎么区分？`tool/result` 属于哪个？**

**判断标准一句话**：这个事实在会话重载后还要存在吗？

| 域 | 要重载后存在吗 | 例子 |
|---|---|---|
| 会话事件 | 要 | `tool/call`、`tool/result`、`user/message` |
| Agent 事件 | 不要，只是当下状态 | `agent/pre-step`、`agent/created`、`agent/status` |
| 能力事件 | 与持久性无关，用途是解耦 | `fs/write-intent`、`tools/*` |

**`tool/result` 是会话事件。** 它会被写进会话日志，重新打开会话后模型还能看到"上一轮调了什么工具、返回了什么"。这是必须在重载后存活的事实。

对比 `agent/status`（比如"正在思考中"）——重启后这个状态没有意义，所以是 agent 事件，进程内实时广播。

第三个域的判断不看持久性，看**耦合**：你要插手某个能力，但不想 import 它的实现，就用能力事件。

## 十一、下一课

第 5 课讲配置：`cordis.yml` 里的 `config` 怎么校验、`Config` 用 schemastery 怎么写、写错了会怎样报错、以及 **profile 和 patch 层叠**——那是 dsh 把 61 个包组装成一个产品的机制。

实验文件：`tmp/cordis-tutorial/probe/`

- `stats.ts` + `reporter.ts` —— 跨插件事件通信
- `waterfall-demo.ts` —— 拦截与短路
- `forget-next.ts` —— 忘记 next 的后果
