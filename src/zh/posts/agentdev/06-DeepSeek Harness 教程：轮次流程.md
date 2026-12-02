---
icon: pen-to-square
date: 2026-11-25
category:
  - Learning Records
tag:
  - Notes
---

# 06 · 轮次流程：一次对话到底怎么转起来的

> DeepSeek Harness 教程 · 第 6 课
> 上一课：[05 · 配置：cordis.yml 里的 config 怎么校验](<./05-DeepSeek Harness 教程：配置与校验.md>)

> **从这里开始进入 dsh 本体。** Cordis 的最后一课（组合与 HMR，讲 profile / bundle / patch）跳过了——那套东西在你要自己打包发行版或写插件时才需要，不影响理解 dsh 怎么跑。需要时随时补。

前五课都在讲底座。这课开始看真正的东西：**一个用户输入进来，到模型回复、工具执行、再回复，中间到底发生了什么。**

## 一、先分清四个词

这四个词在日常中文里都翻译成"轮"或"次"，但在 dsh 里是严格定义的，混用就读不懂文档。

| 词 | 定义 | 类比 |
|---|---|---|
| **轮次**（turn） | 会话中一次对已接纳输入的**排空**过程，直到模型和工具都不再欠工作 | 你问一句，它一直干到你不用等为止 |
| **步骤**（step） | 一次模型请求，加上这次响应引发的工具执行 | 问模型一次，可能顺带跑几个工具 |
| **交互段**（exchange） | 连续的轮次，从首个接纳真人输入的轮次起，到下一个这样的轮次为止 | 一段连续对话 |
| **Round** | 承载一个轮次的外层策略迭代（Goal Round、Ralph Round） | 策略层的外壳，不是每轮都有 |

**关系是嵌套的**：

```
交互段（exchange）
 └── 轮次（turn）        ← 你发一句，它干到底
      ├── 步骤（step）   ← 问模型一次
      ├── 步骤（step）   ← 模型说要调工具，调完再问一次
      └── 步骤（step）
```

**关键点：一个轮次里可以有零个或多个步骤，一个交互段里可以有多个轮次。**

为什么一个轮次能有多个步骤？因为模型可能连续调好几轮工具。它说"我要读这个文件"，工具返回内容，它再说"我要读那个"，直到它觉得够了才输出最终答案。**每次"请求模型"就是一个步骤。**

为什么能有零个步骤？因为 `agent/pre-step` 可以把输入拒绝掉（比如权限不够、或者重复请求被去重），这时候轮次开了但一个步骤都没走。

## 二、主循环长什么样

```mermaid
flowchart TD
    inbox["用户输入进入 inbox"]
    claim["认领：turn/start，取走消息"]
    assemble["组装：解析工具集 + 拼系统提示词"]
    preStep["agent/pre-step waterfall<br/>可拒绝、可改写输入"]
    request["发起请求：prepareCall + 从日志冻结历史"]
    stream["流式接收 llm/stream"]
    hasTool{"模型要求调用工具吗"}
    exec["执行工具<br/>tool/call → pre → execute → post → result"]
    stepEnd["step/end"]
    more{"还欠工作吗"}
    turnEnd["turn/end，agent 回到 idle"]
    inbox --> claim
    claim --> assemble
    assemble --> preStep
    preStep --> request
    request --> stream
    stream --> hasTool
    hasTool -->|要| exec
    hasTool -->|不要| stepEnd
    exec --> stepEnd
    stepEnd --> more
    more -->|有，下一个步骤| request
    more -->|没有| turnEnd
```

这张图是整个 dsh 的主干。后面所有课程讲的东西——工具流水线、上下文压缩、子 agent——都是往这张图的某个节点上挂东西。

## 三、六个阶段，每个阶段谁能插手

### ① 认领：把输入从队列里拿出来

用户输入不是直接进模型的，先进 **inbox（收件箱）**。驱动器被唤醒后：

- 发 `turn/start` —— 轮次开始，写进会话日志
- 从 inbox 认领一条 next-step 输入 + 一条排队的消息
- 发 `agent/inbox/claimed` —— 告诉界面上"这条被取走了"

**为什么要队列而不是直连？** 因为 agent 在跑的时候用户可能又发消息。这些消息排队，等当前步骤结束后再认领，或者在同一个轮次里插进去。这叫 **steering（中途引导）**——你不用等它答完才能补充。

### ② 组装：这次要给模型看什么

两件事：

- **解析工具集** —— 这一步能用哪些工具。注意是"这一步"，不是全局固定
- **拼系统提示词** —— 通过 `system-prompt/assemble` waterfall 组装

然后跑 `agent/pre-step` waterfall。这是**第一个关键插手点**：

```ts
ctx.on('agent/pre-step', async (agent, context, next) => {
  // 可以拒绝：直接 return { reject: true }
  // 可以改写：把 context.messages 换掉
  return next()
})
```

dsh 里有 **17 个插件**监听这个事件（`docs/event-producer-consumer.zh.md` 里 `agent/pre-step` 的监听者列表最长）。它们干的事包括：注入时间上下文、注入 tmux 上下文、检查重复工具调用、压缩历史、注入计划模式提示、注入 skill 说明……

**所有"悄悄往提示词里加东西"的机制，都在这里。** 这是理解 dsh 上下文管理的入口。

### ③ 请求：把历史冻结成一次调用

- `step/start`
- `prepareCall(config, signal)` —— 绑定模型适配器，这一步之后才知道"这次调用支持什么能力"
- 把系统提示词和用户消息**按顺序写进会话日志**（`system/message`、`user/message`）
- **从日志派生并冻结请求** —— 注意，请求是从日志算出来的，不是内存里攒的
- 通过 `llm/stream` waterfall 发起流式请求

**为什么请求要从日志派生？** 因为会话日志才是唯一真源。这样"重新加载会话"和"正在跑会话"走的是同一套逻辑，不会出现内存状态和持久状态对不上的问题。

笔记里那张 `request/context`、`request/header` 的事件也是干这个的——记录"这次请求到底带了什么"，出问题时能精确复现。

### ④ 流式：模型边说边收

- 收到 `StreamChunk*`，每个 chunk 通过 `agent/assistant-stream` 实时推给界面
- 结束时把完整内容作为 `assistant/message` 提交到日志

`llm/stream` 也是 waterfall。dsh 里有 4 个插件监听它：会话标题生成、检查点策略、时间线、以及测试用的回放。

**如果请求失败**，走 `agent/request-error` waterfall。监听者可以返回"重试"或者"保留原始错误"。上下文溢出就是靠这个触发的——先剪枝工具结果，再摘要，还不行才报错。

### ⑤ 工具：这一步最复杂

模型返回的响应里如果带工具调用，驱动器会：

1. **分类** —— 按 `executionMode` 区分：能并发的、必须串行的、需要屏障的
2. **有序前置，并发执行** —— 每个工具走 `tool/call` → `tools/pre-execute` → `tools/execute` → `tools/post-execute`
3. **按模型顺序收集结果** —— 哪个先好不一定，但回喂给模型时按原始顺序排
4. **写 `tool/result`**

第 4 课讲过这条流水线，这里补一点：**并发度是可配的**。`maxParallelToolCalls` 默认 10，设成 1 就是全串行。而且它是 volatile 字段，改了立即生效，不用重挂。

### ⑥ 收尾：判断还要不要继续

`step/end` 之后问一个问题：**还欠工作吗？**

欠工作有三种来源：

| 来源 | 例子 |
|---|---|
| 工具结果要回喂模型 | 最常见，就是"再问一次" |
| 队列里有新输入 | 你中途插了话 |
| 外层策略要求继续 | Goal Round 还没达成的目标 |

有 → 回到第 ③ 步，开下一个步骤。
没有 → 跑 `agent/turn-stopping`（serial 事件，做终止前的最后检查），然后 `turn/end`，agent 回到 idle。

## 四、这个设计解决了什么

先说一句容易写错的话：**dsh 有 while 循环，而且有两层。**

```ts
// packages/core/agent-loop/src/agent.ts:274
private async kick(): Promise<void> {
  try {
    while (await this.turn()) {}   // 轮次循环，循环体只有一行
  } ...
}
```

```ts
// 同一个文件，turn() 内部
while (true) {                                 // 步骤循环
  const decision = await this.preStep(target, { turn, step })
  if (decision.kind === 'reject') { ... return false }
  ...
  if (turnEnds && this.inbox.nextStep.length === 0) break
  target = 'next-step'
}
```

所以正确的说法不是"没有循环"，而是**循环里没有一句产品语义的判断**。

对照传统写法：

```js
while (true) {
  const res = await llm.chat(messages)
  if (!res.toolCalls) break          // ← 产品语义烧进了控制流
  const results = await runTools(res.toolCalls)
  messages.push(res, ...results)
}
```

`if (!res.toolCalls) break` 这句把「模型不要工具 = 本轮结束」硬编码在循环结构上。加"压缩历史"要改循环，加"超时重试"要改循环，加"中途插话"还要改。**循环结构承担了产品决策**，所以它没法被替换——换产品形态就得重写循环。

dsh 把这条语义搬到了两个地方：

| 语义 | 搬去哪 | 形态 |
|---|---|---|
| 模型还要不要工具 | `step()` 的返回值 `StepEndReason \| null` | 数据 |
| 还有没有活要干 | `inbox.hasPending` / `inbox.nextStep.length` | 队列状态 |

于是两层循环的退出条件都只剩一句话：

```ts
if (!this.inbox.hasPending) return false                        // 轮次循环
if (turnEnds && this.inbox.nextStep.length === 0) break          // 步骤循环
```

**循环退化成一个纯粹的排空器（drain）。** 逻辑上等同于 Node 的 event loop——event loop 不知道 HTTP 是什么，只管还有没有待处理的回调；`kick()` 不知道 step 是什么，只管 inbox 里还有没有消息。

至于"循环本身是插件"，实体是这样的：

- `packages/core/agent` 提供 `ctx.agents`，`Agent` 接口的**全部内容只有一个字段** `readonly id: SessionId`，注册表对 agent 内部结构一无所知
- `packages/core/agent-loop` 在 `apply` 里通过 `ctx.agents.setFactory(this)` 把自己插进那个空槽
- 没插上时，`ctx.agents.create()` 直接抛 `no agent factory registered (load an agent-loop plugin)`——不是降级、不是默认实现，是根本不能创建 agent

源码注释说明了动机：Web UI、headless、ACP bridge 全都只依赖 `ctx.agents`，谁都不 import `ReactLoopAgent`。换一种循环风格只换一个包，上层零改动。

还有两个配套细节：

**惰性启动。** `wakeDriver()` 只在 `phase.kind === 'idle'` 时启 driver，`kick()` 结束立刻 `setPhase({ kind: 'idle' })`。没活的时候进程里没有循环在跑。所以 `whenIdle()` 等的是"这一场活动结束"，不是"循环的某一轮"。

**续命钩子。** 退出前会跑 `await this.dispatch.serial('agent/turn-stopping', { turn, signal })`。这是"最后一刻还能否决结束"的唯一入口，也是单轮次能变成多轮次的原因——全在事件里。

注意那段代码把退出条件**写了两遍**，中间隔着事件分发：

```ts
if (turnEnds && this.inbox.nextStep.length === 0) {
  await this.dispatch.serial('agent/turn-stopping', { turn, signal })
  signal.throwIfAborted()
}
if (turnEnds && this.inbox.nextStep.length === 0) break
```

第一次检查决定"是不是真要停了"，是才发事件；发完再检查一次，因为监听器可能刚往里塞了东西。**先让出控制权，再重读状态**——这是整个循环能被插件改写的物理基础。

仓库里的实例：`hooks-claude-code` 用这个实现"Stop hook 阻塞时强制继续"，监听器里 `await` 一个可能跑几秒的外部命令，然后 `agent.steer(...)`。如果 `turn()` 是先 `break` 再发事件，这个插件永远没机会。

## 五、持久和实时，两条线别混

时序里一直在发两类事件，容易看花：

| 类型 | 例子 | 存在哪 | 谁用 |
|---|---|---|---|
| **持久会话事件** | `turn/start`、`step/start`、`user/message`、`assistant/message`、`tool/call`、`tool/result`、`turn/end` | 追加到会话日志 | 回放、重新加载、给模型看历史 |
| **实时 agent 事件** | `agent/status`、`agent/inbox/*`、`agent/assistant-stream`、`agent/pre-step` | 进程内，不落盘 | 界面渲染、策略拦截 |

判断标准还是第 4 课那条：**重载后还要存在吗？**

- 要 → 持久
- 不要，只是"现在正在发生什么" → 实时

一个实际的推论：**想拿可回放的 transcript，读 `session/event`；想做实时交互和拦截，用 `agent/*`。** 官方文档明确写了这条分工。

## 六、源码在哪

```
packages/core/agent-loop/src/
  agent.ts              751 行    Agent 实现，kick/turn/step 都在这
  index.ts              844 行    插件入口，轮次主循环
  inbox.ts              232 行    收件箱
  runtime-context.ts    181 行    运行时上下文投影
  assistant-stream.ts            流式帧封装
  constants.ts            6 行
```

读的顺序：**`index.ts` 先看，`agent.ts` 看细节。** `index.ts` 里搜 `turn/start` 能找到主循环的起点，顺着往下就是这张图。

## 七、自测

1. 一个轮次里能有几个步骤？能是 0 个吗？什么情况会这样？
2. `agent/pre-step` 为什么被 17 个插件监听？它们共同在干一件什么事？
3. 请求为什么要从会话日志"派生"，而不是直接读内存里的 messages？
4. 模型连续调三次工具，这算一个轮次还是三个轮次？算几个步骤？
5. 持久事件和实时事件怎么区分？`agent/assistant-stream` 属于哪个？
6. `kick()` 的循环体为什么能只有一行 `while (await this.turn()) {}`？如果要求"每个轮次至少两个步骤"，该改哪里？

### 答案

**第 1 题：一个轮次能有几个步骤？能是 0 个吗？**

**零个或多个。**

0 个的情况：`agent/pre-step` 拒绝了输入（比如权限检查没过，或者重复请求被去重）。这时轮次开了又关，但一个模型请求都没发。

多个的情况最常见：模型反复调工具，每次请求算一个步骤。

**第 2 题：`agent/pre-step` 为什么被 17 个插件监听？**

因为它们都在做同一件事：**在请求发出前，往上下文里加东西或改东西。**

具体有：注入当前时间（`time-context`）、注入 tmux 环境信息（`tmux-context`）、注入会话引用（`session-reference`）、检查重复工具调用（`repeat-tool-reminder`）、压缩历史（`compaction-basic`）、注入计划模式提示（`plan-mode`）、注入 skill 说明（`tool-skill`）、拉取 agent 指令（`agent-instructions`）……

**这是 dsh 上下文管理的总入口。** 想理解"模型到底看到了什么"，就看谁在这个事件上挂过东西。

**第 3 题：请求为什么要从日志派生？**

因为**会话日志是唯一真源**。

如果请求从内存中的 messages 数组构建，那"正在跑的会话"和"重载后的会话"就是两套逻辑，容易出现不一致：内存里有一句，日志里少一句，重载后行为变了。

从日志派生保证了：**无论新开还是恢复，模型看到的历史完全一样。** 日志里有什么，请求就带什么。

**第 4 题：连续调三次工具，一个轮次还是三个轮次？几个步骤？**

**一个轮次，三个步骤**（假设每次都请求了模型）。

轮次是"从你发消息到它彻底停下来"的整个过程。三次工具调用都在这个过程里，所以是一个轮次。

如果每次工具调用后都重新问模型（通常是这样），那就是三个步骤。如果三个工具能一次性并发执行完，可能只算一个步骤。

**判断标准**：问了几次模型就是几个步骤。

**第 5 题：持久和实时怎么区分？`agent/assistant-stream` 属于哪个？**

判据：**重载后还要存在吗？**

`agent/assistant-stream` 是**实时事件**。它是流式输出的临时帧，用户看到字一个个冒出来靠它。但会话重启后，这些帧没有意义——重新读会从 `assistant/message` 里拿完整内容。

所以它的定位是"UI 渲染用的瞬态数据"，官方文档原话：*实时 `agent/assistant-stream` chunk frame 是瞬态数据*。

对比 `assistant/message`：持久事件，记录了这次模型调用的完整结果，重载后还在。

**第 6 题：`kick()` 的循环体为什么只有一行？要"至少两个步骤"该改哪里？**

因为**退出条件不在循环里**。`turn()` 返回布尔值，这个布尔值只由 `this.inbox.hasPending` 决定——队列里还有没有待处理输入。循环本身就是"反复排空队列"。

「模型不要工具就算完」这条语义在 `step()` 的返回值里（`StepEndReason`），不在 `break` 的条件里。所以换语义不用碰循环结构。

看 `turn()` 里退出那段，条件**写了两遍**：

```ts
if (turnEnds && this.inbox.nextStep.length === 0) {
  await this.dispatch.serial('agent/turn-stopping', { turn, signal })
  signal.throwIfAborted()
}
if (turnEnds && this.inbox.nextStep.length === 0) break
```

这不是重复代码，是**刻意让出一次控制权**：第一次检查决定"是不是真的要停了"，是才发 `turn-stopping`；发完事件再检查一次，因为监听器可能刚刚往里塞了东西。

要"每轮至少两个步骤"，不改 `kick()` 也不改 `turn()`，加监听器：

```ts
ctx.on('agent/turn-stopping', async ({ agent, turn }) => {
  if (turn === 1 && 还差一步) {
    agent.steer(createUserMessage({ content: [{ type: 'text', text: '再检查一遍' }] }))
  }
})
```

`steer()` 的实现就一行：`this.send(input, 'next-step', true)`——塞进 `next-step` 并唤醒。塞进去之后第二次检查不成立，循环继续。

仓库里有现成实例，`hooks-claude-code` 就是靠这个实现"Stop hook 阻塞时强制继续"：

```ts
// packages/experimental/hooks-claude-code/src/index.ts:284
ctx.on('agent/turn-stopping', async ({ agent, turn, signal }) => {
  const merged = await runPoint('Stop', '', stopPayload(agent), { agent, turn, signal })
  if (merged.decision === 'deny') {
    // A blocking Stop hook forces continuation.
    agent.steer(createUserMessage({ content: [{ type: 'text', text: merged.reason ?? 'continue' }], source: CONTEXT_SOURCE }))
  }
})
```

注意这里的顺序：**先等 `runPoint`（可能跑外部命令、可能要几秒），再决定要不要 steer。** 这只有在"发完事件才重新检查"的前提下才成立——如果 `turn()` 是先 break 再发事件，这个插件永远没机会。

顺带一个语义差别：`turn-stopping` 是 `serial` 事件，返回 `void`，续命靠的是**副作用**（往 inbox 塞东西），不是返回值。这和第 4 课讲的 waterfall 拿返回值的模式不同，别混。

## 八、下一课

第 7 课钻进 `agent.ts`，看 Agent 这个对象到底是什么：`ctx.agents` 注册表、agent 的 scope、inbox 怎么排队、`followup()` 和 `send()` 有什么区别、一个 agent 被创建时的 setup 窗口能干什么。

那是理解「为什么 dsh 能同时跑多个 agent」和「子 agent 怎么隔离」的前提。

源码入口：`packages/core/agent-loop/src/agent.ts`、`packages/core/agent/src/runtime-types.ts`。
