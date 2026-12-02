---
icon: pen-to-square
date: 2026-11-25
category:
  - Learning Records
tag:
  - Notes
---

# 07 · Agent 对象与投递语义：一条消息是怎么排队的

> DeepSeek Harness 教程 · 第 7 课  
> 上一课：[06 · 轮次流程：一次对话到底怎么转起来的](<./06-DeepSeek Harness 教程：轮次流程.md>)  
> 前置：[03 · 服务与依赖注入](<./03-DeepSeek Harness 教程：服务与依赖注入.md>)

上一课讲的是流程，这课讲对象。循环体的每一步都在操作同一个东西：`ReactLoopAgent`。它持有什么、怎么接收新输入、多个 agent 之间怎么不互相污染——这三件事决定了 dsh 能不能同时跑一堆 agent 而不乱。

## 一、Agent 没有"消息数组"

先看运行时接口的全部内容（`packages/core/agent/src/runtime-types.ts:191`）：

```ts
interface Agent {
  readonly options: AgentOptions   // 路由兜底与输出控制
  readonly session: Session        // 它驱动的会话，日志是唯一真源
  readonly model: Model            // 可持久化的模型选择
  readonly inbox: Inbox            // 待办队列
  readonly status: AgentStatus     // 'idle' | 'running'
  readonly ctx: Context            // agent 作用域的上下文

  cancel(cause, options?): void
  whenIdle(): Promise<void>
  runMaintenance<T>(task): Promise<T>
  send(message, target, wakeup): void
  followup(message): void
  steer(message): void
  inject(message): void
}
```

六个字段，七个方法。**没有 `messages`，没有 `history`。**

这跟主流 agent 框架的写法不一样。LangChain 那类东西，agent 对象里挂一个 `state.messages` 数组，每次调用往里 push。dsh 里历史在 `session`（可持久化的日志），待办在 `inbox`（从日志折叠出的队列），**agent 自己什么都不存**。

好处很直接：agent 进程重启后，`session` 读回来、`inbox` 折回来，接着跑。如果历史在 agent 的内存里，重启就没了。

还有个细节：更基础的 `Agent` 接口（`packages/core/agent/src/types.ts:16`）只有一行：

```ts
export interface Agent {
  readonly id: SessionId
}
```

上一课讲过这个——注册表只认识 id，运行时接口是 loop 实现自己扩展出来的。

## 二、四个投递入口，全是 `send` 的一行包装

```ts
// packages/core/agent-loop/src/agent.ts:180
followup(input: UserMessage): void { this.send(input, 'next-turn', true) }
steer(input: UserMessage): void    { this.send(input, 'next-step', true) }
inject(input: UserMessage): void   { this.send(input, 'next-step', false) }
```

三个维度：**进哪个队列** × **要不要唤醒**。

| 方法                            | 目标队列        | 唤醒 | 语义            |
| ----------------------------- | ----------- | -- | ------------- |
| `followup`                    | `next-turn` | 是  | 排队成独立的一轮      |
| `steer`                       | `next-step` | 是  | 插到当前轮的下一个步骤   |
| `inject`                      | `next-step` | 否  | 塞上下文，但不启动     |
| `send(msg,'next-turn',false)` | `next-turn` | 否  | 有包装函数缺失，几乎没人用 |

`inject` 和 `steer` 的区别只有最后那个布尔值。但后果完全不同：**一个会启动 agent，一个只在已经跑起来时才生效。**

`send` 里还有一段特殊处理：

```ts
send(message: UserMessage, target: InboxTarget, wakeup: boolean): void {
  const wakingAfterAbort = wakeup && this.phase.kind !== 'idle' && this.phase.abort.signal.aborted
  const resolvedTarget = wakingAfterAbort ? 'next-turn' : target
  this.inbox.splice(resolvedTarget, Infinity, 0, [message])
  if (wakeup) this.wakeDriver(wakingAfterAbort)
}
```

`wakingAfterAbort` 这一行的意思是：**如果当前活动已经被中止了，唤醒型输入会被强制降级到 `next-turn`。** 理由是中止的活动不能再接纳新步骤——它的 abort signal 已经触发，下一个 `signal.throwIfAborted()` 就会把它打断。所以只能等下一轮。

一句注释写得很清楚：

> Waking input cannot join an aborted activity, so it starts the next turn.

## 三、真正决定行为的是 `claim`

四个入口只决定消息进哪个队列。**什么时候被消费、一次消费几条**，由 `claim` 决定（`packages/core/agent-loop/src/inbox.ts:108`）：

```ts
claim(target: InboxTarget, turn: number): UserMessage[] {
  const claimed = this.mutate('next-step', 0, this.nextStep.length, [], false)
  if (target === 'next-turn') claimed.push(...this.mutate('next-turn', 0, 1, [], false))
  for (const message of claimed) this.dispatch.emit('agent/inbox/claimed', { message, turn })
  return claimed
}
```

就四行，但有两个不对称：

1. **`next-step` 每次都全取**（`0, this.nextStep.length`），不管 `target` 是什么
2. **`next-turn` 每次只取 1 条**（`0, 1`），而且只有 `target === 'next-turn'` 才取

   把这段逻辑单独跑一遍，三个场景：

```
场景 A：3 条 followup（都进 next-turn）
  排队: next-turn=[F1,F2,F3] next-step=[]
  step 1 (target=next-turn) 认领: [F1]  剩余: turn=[F2,F3] step=[]

场景 B：3 条 steer（都进 next-step）
  排队: next-turn=[] next-step=[S1,S2,S3]
  step 1 (target=next-turn) 认领: [S1,S2,S3]  剩余: turn=[] step=[]

场景 C：混合
  排队: next-turn=[F1,F2] next-step=[S1]
  step 1 (target=next-turn) 认领: [S1,F1]  剩余: turn=[F2] step=[]
```

三件事一眼看清：

**A：每条 followup 独占一个轮次。** 三条 followup 不是"三条消息一起处理"，是"三轮对话"。`claim` 只取 1 条，取完 `next-step` 为空，`turn()` 里 `if (turnEnds && inbox.nextStep.length === 0) break` 成立，这一轮结束；`turn()` 返回 `inbox.hasPending`（还有 F2、F3）→ `true` → 开下一轮，再取 F2。接口注释原话：

> The item becomes the sole ordinary message of its own turn.

**B：三条 steer 合并成一个步骤。** 全部塞进一次模型请求的上下文里。它们不是三次交互，是"在你正在干活的时候，我连续说了三句话，你下一次抬头一起看到"。

**C：`next-step` 排在 `next-turn` 前面。** 认领结果是 `[S1, F1]` 而不是 `[F1, S1]`。因为代码先取 `next-step`，再 push `next-turn`。所以**注入的上下文永远排在你那句用户输入之前**。

最后一条容易踩坑：如果你用 `inject` 塞了一段"当前时间"，同时用户发了新消息 `followup`，模型看到的是 `[当前时间, 用户消息]`，顺序是对的。反过来想靠 push 顺序控制是没用的，得看 `claim` 怎么写。

流程上就是这样：

```mermaid
flowchart TB
    entryFollowup["followup(message)"]
    entrySteer["steer(message)"]
    entryInject["inject(message)"]
    queueTurn["next-turn 队列"]
    queueStep["next-step 队列"]
    claimNode["claim(target, turn)"]
    stepContext["一个 step 的上下文"]

    entryFollowup -->|"独占一轮"| queueTurn
    entrySteer -->|"多条合并"| queueStep
    entryInject -->|"不唤醒"| queueStep
    queueTurn -->|"只取 1 条"| claimNode
    queueStep -->|"全取"| claimNode
    claimNode -->|"next-step 在前"| stepContext
```

## 四、inbox 不是内存数组

`inbox` 的读写全走 `splice`：

```ts
append(target, message) {
  this.splice(target, this.readState()[target].length, 0, [message])
}
```

`readState()` 返回的是从会话日志折叠出来的状态（`packages/core/agent-loop/src/inbox.ts:29` 的 `init` / `apply`）。也就是说**队列本身就是会话日志的一部分**，不是内存里的临时数组。

所以"排队中的消息"能跨进程重启。断线重连后 `next-turn` 里剩下的两条 followup 还在，接着跑。

代价是每次读写都要折叠日志。收益是「正在跑的会话」和「重载后的会话」走同一套逻辑——上一课讲的"请求从日志派生"是同一个原则的另一面。

## 五、scope：每个 agent 一个 fiber

`Agent.ctx` 那行注释：

> Agent-scoped context; its contributions are agent-local, unwind on disposal, and reject registration afterward.

物理实现只有三行（`packages/core/scope/src/index.ts:137`）：

```ts
export function createScope(ctx: Context, key: ScopeKey, options?): Scope {
  if (options?.parent !== undefined) bindScopeParent(key, options.parent)
  const fiber = ctx.plugin(scope)
  const scoped: Context = fiber.ctx.extend({ [kScope]: key })
  ...
}
```

`ctx.plugin(scope)` —— **每个 scope 就是一个 Cordis 子插件 fiber**，有自己的 uid、自己的 disposer、自己的 effect 清单。第 2 课讲的卸载机制直接生效，不需要为 agent 特写一套清理逻辑。

跑一下验证：

```
scopeOf(a.ctx) 是 keyA: true
scopeOf(b.ctx) 是 keyB: true
两个 scope 的 ctx 是同一个对象吗: false
a.ctx.fiber.uid = 1  b.ctx.fiber.uid = 2
发一次全局 ping -> root=1 a=1 b=1
a.dispose() 后再发 -> root=2 a=1 b=2
b.dispose() 后再发 -> root=3 a=1 b=2
```

最后三行是关键：`a.dispose()` 之后 `aHits` 停在 1 不再增长，而 `bHits` 继续涨。**agent A 卸载只撤销 A 的注册，B 和全局的一个不动。**

两个方向的作用域规则（`docs/subsystems/scope.zh.md` 原文）：

> registration views inherit DOWN the chain (a child scope sees its ancestors' layers), and event admission extends UP it (a listener tagged with an ancestor receives events dispatched to a descendant key)

翻译过来：

- **注册向下继承**：子 agent 能看到父 agent 注册的工具、提示词片段
- **事件向上冒泡**：父 agent 的监听器能收到子 agent 的事件

反过来不行。源码注释说得更直接：

> A tag BELOW the dispatch key stays excluded — events flow up the chain, never down.

**子 agent 看不到父 agent 的事件。** 这条保证了子 agent 的行为不会因为父 agent 的监听器而变——父能观察子，子不能反过来看父。

这就是 subagent 隔离的物理基础，也是"一个 agent 崩了不影响别的 agent"的原因：它们本来就在不同的 fiber 里。

## 六、setup 窗口：能组装，不能驱动

`ctx.agents.create()` 接受一个 `setup` 回调。这个窗口的契约写得很明确（`packages/core/agent/src/index.ts:113`）：

> **Setup composes, it never drives**: the callback is trusted same-process code and receives the full scoped context, so this is a contract rather than a runtime restriction. Drive the agent only after creation resolves.

**能做的**（原文列举）：注册 scoped 工具、提示词片段与变量、`restrict()`、监听器、await 子插件。

而且这些都保证在 `agent/created` 事件和第一次提示词组装**之前**就位。

**不能做的**：驱动 agent。`followup` / `steer` 在 setup 里调没有意义——此时 agent 还没进 registry，`wakeDriver` 里的 `this.loopCtx.agents.withInitiator(...)` 找不到自己。

注意这里是"契约"不是"运行时限制"。代码层面你调了不一定报错，但行为未定义。原文特意区分了这一点，因为它信任的是同进程代码。

还有个同步收尾钩子：

```ts
setup 可以返回 AgentSetupCommit
factory 在所有 await 结束后、注册表发布之前，同步调用它的 commit()
```

用途是让「可变供给」在发布的精确边界上重新校验一次。比如 setup 里查了权限，commit 时再确认一次——中间可能被别人改了。

## 七、AgentHandle 是 capability，不是查询结果

```ts
export interface AgentHandle {
  agent: Agent
  dispose(): Promise<void>
}
```

注释里这句是本课最该记住的：

> The disposer is a CAPABILITY: among consumers, only the holder can tear this agent down.

**谁创建，谁才能销毁。** `ctx.agents.get(id)` 返回的是裸 `Agent`，上面没有 `dispose`。

所以子 agent 的所有权链条是明确的：父 agent 创建子 agent，父拿着 handle，父能杀子；别人就算 `get` 到那个 id，也只能给它发消息，杀不掉。

`dispose()` 干的事（注释原文）：停循环 → 等它退出 → 从注册表移除 → 从 store 删会话 → 最后拆 scope。

注意顺序：**先停，再拆。** 反过来的话，还在跑的循环会往一个已经被拆掉的 scope 里注册东西，撞上第 2 课讲的 `INACTIVE_EFFECT`。

还有一类没有 handle 的 agent：

> Config-created agents (the loop's own startup) are owned by the loop fiber and never need a handle.

`cordis.yml` 里配的那个 agent 由 loop 自己的 fiber 拥有，跟着 loop 一起死。它没有"外部创建者"，自然也不需要 handle。

## 八、小结

一条消息进来，路径是这样的：

1. 调用方选一个入口（`followup` / `steer` / `inject`），本质是 `send(msg, target, wakeup)`
2. `send` 检查是否处于中止状态，必要时把 target 降级到 `next-turn`
3. 消息通过 `splice` 写进 inbox，**同时写进会话日志**
4. `wakeup` 为真且当前 idle → `wakeDriver()` 起一个 driver
5. driver 在 `preStep` 里 `claim`，按「next-step 全取、next-turn 取 1 条」组装这次的上下文
6. 组装好的内容进 `agent/pre-step` 事件，17 个插件往里加东西
7. 请求发出

四个入口的差别，全在**第 1 步的两个参数**和**第 5 步的 `claim` 规则**上。中间没有任何分支判断。

## 九、自测

1. `Agent` 运行时接口为什么没有 `messages` 字段？历史存在哪？
2. `steer` 和 `inject` 的实现只差一个布尔值，后果差别有多大？
3. 用户连续发三条 `followup`，模型会看到一次包含三条消息的请求，还是三次请求？
4. 为什么 `next-step` 的认领结果是排在 `next-turn` 前面？
5. `ctx.agents.get(id)` 拿到的 Agent 能不能销毁？为什么这样设计？
6. setup 里为什么不能调 `followup`？

### 答案

**第 1 题：为什么没有 `messages`？**

历史在 `session`，待办在 `inbox`，两者都是**从会话日志折叠/派生**的。agent 自己不持有对话状态。

原因是重启：agent 进程重启后，`session` 读回来、`inbox` 折回来，接着跑。如果历史在内存数组里，重启就丢了。这跟上一课"请求从日志派生"是同一条原则。

**第 2 题：`steer` 和 `inject` 差多大？**

```ts
steer(input)  { this.send(input, 'next-step', true) }   // 唤醒
inject(input) { this.send(input, 'next-step', false) }  // 不唤醒
```

- `steer` 在 idle 时会**启动**一个轮次，agent 立刻开始处理
- `inject` 在 idle 时**什么都不发生**，消息躺在队列里，直到有别的 `followup`/`steer` 把它唤醒

所以 `inject` 只能用来"给正在跑的 agent 补上下文"，不能用来"叫醒它干活"。用错了会表现为"我塞了东西但没反应"。

**第 3 题：三条 followup 是几次请求？**

**三轮，每轮一个请求**（假设每轮模型不再调工具）。

`claim` 对 `next-turn` 是 `0, 1`——只取一条。取完 `next-step` 为空，`turn()` 就 `break`，然后因为 `inbox.hasPending` 还是 true，返回 `true` 开下一轮。

接口注释确认了这点：*The item becomes the sole ordinary message of its own turn.*

**第 4 题：为什么 `next-step` 在前？**

因为 `claim` 的取数顺序：

```ts
const claimed = this.mutate('next-step', 0, this.nextStep.length, [], false)  // 先
if (target === 'next-turn') claimed.push(...this.mutate('next-turn', 0, 1, [], false))  // 后
```

效果是**注入的上下文排在你那句用户输入之前**。这是对的：时间、环境、历史压缩摘要这类东西应该出现在用户问题前面，而不是后面。

**第 5 题：`get()` 拿到的能不能销毁？**


**不能。** `ctx.agents.get(id)` 返回裸 `Agent`，没有 `dispose`。只有创建时拿到的 `AgentHandle` 才有。

注释把 disposer 称为 **capability**：只有持有者能拆。这是最小权限——子 agent 由父创建，父持有 handle，父能杀子；第三方就算知道 id，也只能发消息。

顺带 `dispose()` 的顺序是先停循环再拆 scope，反了会撞 `INACTIVE_EFFECT`。

**第 6 题：setup 里为什么不能 `followup`？**

因为此时 agent 还没进注册表。`followup` → `send` → `wakeDriver` → `this.loopCtx.agents.withInitiator(this, ...)`，而注册表里还没有这个 agent，找不到发起者。

官方措辞是"契约而不是运行时限制"——代码不拦你，但行为未定义。正确做法是等 `create()` 的 Promise resolve 之后再驱动。

## 十、下一课

第 8 课讲工具系统：工具怎么注册、参数 schema 怎么从 TypeScript 类型生成、`ctx.tools.resolve()` 怎么按 agent 过滤（这里会用到本节课的 scope），以及权限拦截挂在哪。

源码入口：`packages/core/tools/src/index.ts`、`packages/core/tool-*/`。
