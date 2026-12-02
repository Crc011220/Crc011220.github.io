---
icon: pen-to-square
date: 2026-12-02
category:
  - Learning Records
tag:
  - Notes
---

# 08 · 工具系统：一个工具要声明多少东西

> DeepSeek Harness 教程 · 第 8 课
> 上一课：[07 · Agent 对象与投递语义](<./07-DeepSeek Harness 教程：Agent 对象与投递语义.md>)
> 前置：[04 · 事件与分发模式](<./04-DeepSeek Harness 教程：事件与分发模式.md>)

工具是 agent 唯一能真正干活的通道。别的都在读、在组装、在传话，只有工具会执行外部动作。

这课讲三件事：**怎么定义一个工具、怎么让它只对某些 agent 可见、一次调用在拒绝之前要过几道关。**

## 一、工具是一个对象，不是一个函数

最小形态（`packages/core/tools/src/schema.ts:555` 的 `defineTool`）：

```ts
const tool = defineTool({
  name: 'read_file',
  description: '读一个文件的指定行范围',
  parameters: {
    path: { type: 'string', required: true, description: '文件路径' },
    offset: { type: 'number', description: '起始行' },
  },
  output: {
    schema: { type: 'object', additionalProperties: false, properties: { /* ... */ } },
    render: (args, value) => [{ type: 'text', text: JSON.stringify(value) }],
  },
  execute: async (args, exec) => ({ content: '', truncated: false }),
})
```

五块内容，缺一不可：`name` / `description` / `parameters` / **`output`** / `execute`。

`output` 是强制的，这点和大多数框架不同。`ToolDefinition` 的类型定义里它不是可选的（`packages/core/tools/src/contracts.ts:26`）：

```ts
export interface ToolDefinition extends ToolSchema {
  readonly output: ToolOutputDefinition
  execute(args: unknown, exec: ToolRunContext): Promise<unknown>
  projectContent?(...): ContentBlock[] | undefined
  transformContent?(...): ContentBlock[] | undefined
}
```

`output` 里必须有 `schema` 和 `render`。**工具不能返回一个字符串了事**——必须声明这个返回值长什么样，再提供一个把它变成模型可读内容的函数。

注册时校验得很硬（`packages/core/tools/src/index.ts:128`）：

```ts
if (output === undefined || typeof output !== 'object'
  || typeof output.render !== 'function'
  || (output.presentationMeta !== undefined && typeof output.presentationMeta !== 'function')) {
  throw new TypeError(`tool "${name}" must declare output { schema, render, presentationMeta? }`)
}
assertSupportedJsonSchema(output.schema)
```

## 二、`parameters` 不是标准 JSON Schema

上面那个 `parameters` 里有个可疑的写法：`required: true` 写在**字段里**。标准 JSON Schema 里 `required` 是顶层数组，不是字段属性。

这是 dsh 自己的简化 DSL。`defineTool` 会转换它。实跑一下：

```
=== 生成给模型的 parameters ===
{
  "type": "object",
  "properties": {
    "path": { "type": "string", "description": "文件路径" },
    "offset": { "type": "number", "description": "起始行" },
    "mode": { "type": "string", "description": "读取模式", "enum": ["text", "binary"] }
  },
  "required": ["path"]
}
```

字段级的 `required: true` 被提升到顶层 `required` 数组。作者不用手写那个数组，也不容易写漏。

同一个 schema 还顺手生成了运行时校验函数。五种输入的实测：

```
✓ 正确
✗ 缺必填 path: missing required property "path"
✗ 类型错: "path" must be a string
✗ enum 不匹配: "mode" must be one of ["text","binary"]
✓ 多余字段
```

前四条是正常校验。**第五条值得注意：多余字段被放行了。**

因为 `defineTool` 生成的 `parameters` 里**没有** `additionalProperties: false`。而 `output.schema` 那边是硬要求：

```ts
assertSupportedJsonSchema(output.schema)
// 报错实例：unsupported JSON schema: schema.additionalProperties must be explicitly true or false
```

**输入宽松，输出严格。** 这是刻意的不对称：

- **输入**：模型可能多传字段（从上下文里抄来的、旧版本残留的），宽容处理，不因为多余字段就整个调用失败
- **输出**：工具必须精确符合自己的声明，否则 `render` 会拿到意料之外的结构

顺带一个坑：写 `output.schema` 时**每个 object 都必须显式写 `additionalProperties`**，写 `true` 也行，但不能省略。我第一次跑实验就是漏了这个直接抛 `JsonSchemaError`。

## 三、`register` 返回 disposer，还会拦三种情况

```ts
register(definition: ToolDefinition, options: ToolRegistrationOptions = {}): () => void
```

返回值是撤销函数，跟 `ctx.on` 一样。注册属于插件 fiber，插件卸载自动撤销——第 2 课那套机制直接生效。

除了 `output` 校验，还拦两种情况：

**超时必须正有限数。**

```ts
if (timeoutMs !== undefined && (!Number.isFinite(timeoutMs) || timeoutMs <= 0)) {
  throw new TypeError(`tool "${name}" timeoutMs must be a positive finite number`)
}
```

**`run_code` 是保留名。**

```ts
if (name === RUN_CODE_NAME) {
  throw new Error(`tool name "run_code" is reserved for the PTC mode presentation transport and cannot be registered or shadowed`)
}
```

注释解释了为什么无条件保留：

> Reserved unconditionally: any agent may select a code mode for itself, so a name free to take under the deployment default would become a collision the moment a preset mounted.

意思是：部署默认没开代码模式，不代表以后不开。如果现在允许注册 `run_code`，某天某个 agent 自己切到代码模式，名字就撞了。所以宁可从第一天就禁掉。

## 四、工具按 agent 分层，而且能互相遮蔽

`ToolsService` 内部不是一个 Map，是 `ScopedLayers`：

```ts
private readonly layers = new ScopedLayers(scope => new ToolLayer(scope), () => { this.ctx.emit('tools/change') })
private readonly guards = new ScopedLayers(() => new GuardLayer(), () => {})
```

`register` 的作用域由**调用时的 ctx** 决定：

- 在全局 ctx 注册 → 所有 agent 可见
- 在 `agent.ctx` 注册 → 只有那个 agent 可见

`register` 的注释写明了优先级：

> Scoped tools shadow globals; duplicates within one layer and the reserved `run_code` name fail.

**近的遮蔽远的。** agent 自己注册的同名工具会盖住全局的，不报错——这是有意的，子 agent 可以用自己的实现覆盖父级的。

另一个方向是 `restrict`，它只能收窄不能扩张：

```ts
restrict(filter: ToolRestriction): () => void
```

而且**只能在 agent 作用域内调**：

```ts
const scope = scopeOf(this.ctx)
if (scope === undefined) {
  throw new Error('tools.restrict() requires a scoped context (agent.ctx): a context-global restriction would mask every agent — deny the tool for the intended agent instead')
}
```

全局调直接报错，理由写在错误信息里：全局限制会把**所有** agent 都遮住，那是误用。想禁某个工具，去目标 agent 的 ctx 里禁。

还有两个防御：

```ts
if (allow === undefined && deny === undefined) {
  throw new Error('tools.restrict({}) is a no-op: pass `allow` and/or `deny` (an empty filter is almost always a materialized-empty-config bug)')
}
```

空过滤器报错。注释说得很实在：**空过滤器几乎总是配置展开成空的 bug**，不是真的想限制。与其静默无效，不如炸出来。

```ts
const unknown = [...allow ?? [], ...deny ?? []].filter(name => !known.has(name))
if (unknown.length > 0) {
  throw new Error(`tools.restrict() names unknown global tool ...; known global tools: ${[...known].sort().join(', ')}`)
}
```

写了不存在的工具名也报错，还把已知的全列出来。省得你 debug"为什么没生效"。

多条 `restrict` 之间是**交集**：只能越限越少。

## 五、`when`：按步骤决定，不是按插件启动决定

`register` 的第二个参数：

```ts
export interface ToolRegistrationOptions {
  when?: (context: ToolActivationContext) => boolean | Promise<boolean>
}
```

注释说了它的语义：

> Decide whether the step's requests may call the tool. Omission enables it. False excludes it from both declarations and dispatch; rejection fails step preparation. Conditions must not mutate registrations or start tool work.

关键两句：

- **`false` 时连声明都不发**，模型根本看不到这个工具存在，不是"看到了但调不动"
- **每个步骤都判断一次**，不是启动时算一次

所以同一个工具可能第 1 步可见、第 5 步不可见。典型用途：只有当前会话有某个服务时才暴露对应工具。

这也解释了 Bash 工具那个奇怪的注册写法（`packages/shell/tool-bash/src/index.ts:587`）：

```ts
if (!backgroundEnabled) {
  ctx.tools.register(bashTool(undefined))
  return
}
let foregroundOnly = ctx.get('jobs') === undefined ? ctx.tools.register(bashTool(undefined)) : undefined
ctx.inject(['jobs'], (jobCtx) => {
  foregroundOnly?.()
  foregroundOnly = undefined
  const unregister = ctx.tools.register(bashTool(jobCtx.jobs))
  ...
})
```

`jobs` 服务来了就**换一个工具定义**：`bashTool(undefined)` 没有 `run_in_background` 参数，`bashTool(jobs)` 有。参数列表是运行时拼的，不是静态的。

## 六、一次调用要过五道关

```mermaid
flowchart TD
    preExec["tools/pre-execute<br/>allow / deny / cancel / ask"]
    askNode["ask → approval 服务<br/>问用户一次"]
    guardNode["guard 检查<br/>只能拒，不能放"]
    execNode["tools/execute<br/>工具自己的 execute()"]
    postNode["tools/post-execute<br/>accept 或 block"]
    resultNode["tools/result<br/>只观察，结果已冻结"]
    denyNode["错误结果 isError"]

    preExec -->|deny 或 cancel| denyNode
    preExec -->|ask| askNode
    preExec -->|allow| guardNode
    askNode -->|用户允许| guardNode
    askNode -->|用户拒绝| denyNode
    guardNode -->|放行| execNode
    guardNode -->|拒绝| denyNode
    execNode --> postNode
    denyNode --> postNode
    postNode --> resultNode
```

`prepare()` 里的实际代码（`packages/core/tools/src/pipeline.ts:199`）就三十行：

```ts
const gate = await this.ctx.waterfall(carrier, 'tools/pre-execute', exec, () => ({ kind: 'allow' }))
const askResolution = gate.kind === 'ask'
  ? await this.serviceAsk(exec, gate)
  : { decision: gate, approvalCancelled: false }
const { decision } = askResolution
...
const denial = decision.kind === 'allow' ? this.tools.checkGuards(exec) : decision
if (denial !== undefined) {
  return { kind: 'post-result', exec, result: this.materializeFinalResult({
    content: [{ type: 'text', text: `Error: ${denial.reason}` }],
    isError: true,
    ...
  }) }
}
return { kind: 'dispatch', exec }
```

四个决策类型（`contracts.ts:375`）：

```ts
export type PreToolDecision =
  | { kind: 'allow' }
  | { kind: 'deny'; reason: string; info?: ToolErrorInfo }
  | { kind: 'cancel' }
  | { kind: 'ask'; reason?: string; displayReason?: Localized }
```

`ask` 会通过 `ctx.get('approval')` 问用户一次。注意是**机会性消费**，没装审批服务时不会崩，而是保守降级：

```ts
const approval = this.ctx.get('approval')
if (approval === undefined) {
  return { decision: approvalDenial(`tool "${exec.name}" requires approval (not yet supported)`, APPROVAL_UNAVAILABLE), ... }
}
```

**降级为 deny，不是 allow。** 注释原话是 *keeps the historical degrade to deny*——这是安全设计里的 fail-closed：拿不到许可就当没许可。

四种审批结果只有一种放行：

| 结果 | 决策 | 错误码 |
|---|---|---|
| `allowed-once` | allow | — |
| `rejected` | deny（用户拒绝） | `APPROVAL_REJECTED` |
| `cancelled` | deny（审批被取消） | `APPROVAL_CANCELLED` |
| `unavailable` | deny（没有审批通道） | `APPROVAL_UNAVAILABLE` |

后三种都拒绝，但错误码不同。注释说明了理由：*so the model can tell a human "no" from an absent approval channel*——模型需要知道是人拒绝了它，还是这个部署根本没有审批能力。这两种情况它该做的事不一样：前者换方案，后者告诉你"这个环境干不了"。

## 七、guard 在最后，而且是单向的

`checkGuards` 的位置值得单独说：它在 `pre-execute` **之后**，在工具本体之前。

为什么？注释给了答案：

> A monotonic execution guard evaluated after every `tools/pre-execute` listener and before the tool body. Returning a reason denies the call; returning `undefined` leaves it unchanged. **Because guards have no allow result, listener ordering cannot turn a denial back into permission.**

三句话，三个设计决定：

1. **在 pre-execute 之后** —— 前面的监听器可能改过参数（脱敏、展开路径），guard 看到的是改过之后的参数。安全检查必须看最终值。
2. **没有 `allow` 返回值** —— guard 只能返回拒绝理由或 `undefined`。
3. **所以顺序不影响安全性** —— 因为没有 `allow`，谁先谁后都不能把已经拒绝的调用翻回来。

对比 `pre-execute`：它是 waterfall，监听器可以 `allow` 也可以 `deny`，**顺序决定结果**。一个恶意或写错的监听器插在前面 `return { kind: 'allow' }`，后面的拒绝就失效了（短路了）。

`guard` 用"表达力更弱"换来了"顺序无关"。这是安全设计里的标准手法：**把不可逆的判断单独拉出来，去掉它的正向权限。**

`checkGuards` 的遍历顺序也交给框架：

```ts
for (const layer of [this.guards.global, ...this.guards.chainLayers(exec.agent)]) {
  for (const guard of layer.guards.values()) {
    const denial = guard(exec)
```

全局 guard 先跑，然后沿 scope 链往下。第一个返回理由的就赢——但因为没有肯定性返回，谁赢都一样，只是错误信息不同。

## 八、结果阶段：两个决策，四个约束

`post-execute` 的决策类型（`contracts.ts:386`）：

```ts
export type PostToolDecision =
  | { kind: 'accept'; content?: ContentBlock[]; value?: never; additionalContexts?: UserMessage[] }
  | { kind: 'accept'; value: JsonValue; content?: never; additionalContexts?: UserMessage[] }
  | { kind: 'block'; feedback: ContentBlock[]; info?: ToolErrorInfo; additionalContexts?: UserMessage[] }
```

`accept` 有两个变体，靠 `value?: never` / `content?: never` 互斥——这是第 00 课讲的判别联合的实用写法：**同一时刻只能替换一个投影**。

代码里有三道运行时断言兜着：

```ts
if (Object.hasOwn(decision, 'content') && Object.hasOwn(decision, 'value')) {
  throw new TypeError('tools/post-execute accept decision cannot replace both value and content')
}
...
if (Object.hasOwn(decision, 'value') && result.isError) {
  throw new TypeError('tools/post-execute cannot replace the value of a failed result')
}
```

- 不能同时替换 `value` 和 `content`
- 不能替换失败结果的 `value`（失败了就没有"规范值"可替换）
- 替换 `value` 会重新走一遍 `render`（`createSuccessResult`），不是直接改文本

`block` 是另一个方向：把成功结果翻成错误，`feedback` 成为错误内容。用途是"工具跑成功了但结果不可用"——比如返回了空文件、或者匹配到了不该给模型看的东西。`spill-policy` 那个例子（第 01 课）用的就是 `accept + content` 替换。

`additionalContexts` 两个分支都有。它把内容塞进下一轮请求的上下文，但**不占用工具结果本身的位置**。第 07 课讲的 `inject` 是同一类东西。

## 九、两个观众

工具的输出有两套呈现：

| 观众 | 看什么 | 谁决定 |
|---|---|---|
| 模型 | `output.render()` 产出的 `ContentBlock[]` | 工具的 `render` |
| 人（UI） | `presentationMeta()` 产出的 JSON | 工具的 `presentationMeta` |

`presentation.ts` 里 `ToolCallView` 有三种（通用 / 终端 / 差异），`ToolResultView` 有六种（通用 / 终端 / 差异 / 搜索 / 读取 / 网页）。都是判别联合，UI 按 `kind` 分支渲染。

分开的理由很实际：模型需要的是**文本**，人需要的是**结构**。同一个 bash 结果，模型看到的是 `exitCode: 0\nstdout: ...` 这样的文本，UI 看到的是 `{ kind: 'terminal', exitCode: 0, ... }` 这样的对象，用来画一个带颜色的终端块。

塞给模型的内容要短、要省 token；给人看的要全、要好读。强行用一套格式会两头都做不好。

## 十、小结

定义一个工具的完整清单：

1. `name` + `description`（描述是给模型看的，决定它会不会调，值得认真写）
2. `parameters` 用简化 DSL，`required: true` 写在字段上
3. `output.schema` 必须显式 `additionalProperties`，必须是受支持子集
4. `output.render` 把规范值变成模型可读内容
5. `execute(args, exec)` 返回符合 `output.schema` 的值，必须响应 `exec.signal`
6. `ctx.tools.register(tool)` 拿到 disposer

想控制可见性，用 `restrict`（收窄）或 `when`（按步骤判断）。想拦调用，用 `pre-execute` 监听器（能放能拒，看顺序）或 `guard`（只能拒，顺序无关）。

## 十一、自测

1. 为什么 `output` 是强制的，工具不能只返回一个字符串？
2. `parameters` 里 `required: true` 写在字段上，和标准 JSON Schema 差在哪，谁负责转换？
3. 输入端多余字段被放行，输出端 `additionalProperties` 必须显式写——这个不对称的理由是什么？
4. `guard` 为什么放在 `pre-execute` 之后？它为什么故意没有 `allow` 返回值？
5. `when` 返回 `false` 时，模型还能看到这个工具吗？
6. `ctx.tools.restrict({ allow: ['bash'] })` 在全局 ctx 调用会怎样？
7. `pre-execute` 返回 `ask`，但这个部署没装审批服务。放行还是拒绝？

### 答案

**第 1 题：为什么 `output` 强制？**

因为没有 `output.schema`，就无法保证工具返回值是可校验的；没有 `render`，就无法决定模型看到什么。

具体收益有三条：`post-execute` 的 `accept + value` 分支需要重新 `render`（不知道 schema 就没办法）；UI 需要 `presentationMeta` 从规范值里提取结构；失败时的类型判断也需要知道预期形状。

一条字符串返回值能跑，但整条流水线的替换、渲染、展示都会失去依据。

**第 2 题：`required: true` 的差异？**

标准 JSON Schema 是顶层 `required: ["path"]` 数组，作者写的是字段级 `required: true`。

`defineTool` 内部调 `parameterSchemaSpecToJsonSchema(options.parameters)` 转换。实测输出确认了字段级标记被提取成顶层数组。

好处是不用手写数组、不会漏，而且 schema 和字段挨在一起，读起来更近。

**第 3 题：为什么输入宽松输出严格？**

- **输入**来自模型，模型可能多传字段（旧上下文里残留的、从别的工具示例抄来的）。因为多余字段就整天失败，代价远大于收益。
- **输出**由工具自己产生，必须精确符合声明。`render` 会按声明的结构取值，多一个字段意味着实现和声明不一致，那是 bug，应该炸。

所以 `assertSupportedJsonSchema` 对 `output.schema` 强制要求 `additionalProperties` 显式，而 `parameters` 那边不加这个约束。

**第 4 题：guard 为什么在最后、为什么没有 allow？**

**放最后**：前面的 `pre-execute` 监听器可能改参数。安全检查必须看最终值，不能看改之前的原始值。

**没有 `allow`**：因为 `pre-execute` 是 waterfall，先注册的监听器 `return { kind: 'allow' }` 就短路了后面所有检查。如果 guard 也能 allow，插在前面就能翻盘。去掉正向返回值之后，**顺序不再影响安全性**——只能拒，谁先谁后都是拒。

这条注释原话是 *Because guards have no allow result, listener ordering cannot turn a denial back into permission.*

**第 5 题：`when` 返回 `false`，模型还看得到吗？**

**看不到。** 注释写的是 *False excludes it from both declarations and dispatch*——声明和分发都排除。

不是"模型看到了但调用会失败"，是**工具从它的世界消失**。这样做省 token，也防止模型反复尝试一个不可用的工具。

**第 6 题：全局调 `restrict` 会怎样？**

**直接抛错：**

```
tools.restrict() requires a scoped context (agent.ctx): a context-global restriction would mask every agent — deny the tool for the intended agent instead
```

因为全局限制会把所有 agent 都遮住，几乎不可能是真想要的效果。错误信息直接给了替代方案：去目标 agent 的 ctx 里禁。

类似地，`restrict({})` 也会抛错——空过滤器几乎总是配置展开成空的 bug，静默无效比报错更难查。

**第 7 题：没装审批服务，`ask` 是放行还是拒绝？**

**拒绝。** 返回 `approvalDenial(..., APPROVAL_UNAVAILABLE)`。

代码是：

```ts
const approval = this.ctx.get('approval')
if (approval === undefined) {
  return { decision: approvalDenial(`tool "${exec.name}" requires approval (not yet supported)`, APPROVAL_UNAVAILABLE), ... }
}
```

这叫 fail-closed：拿不到许可就当没许可。反过来的写法（`approval === undefined` 就放行）看上去"更宽容"，实际上是把所有审批点变成了装了服务才生效的装饰——**少装一个插件就静默失去全部保护**，这是最危险的那类漏洞。

同一个函数还处理了"有审批服务但没有 agent"的情况：

```ts
if (exec.agent === undefined) {
  return { decision: approvalDenial(`... no agent to route it through`, APPROVAL_UNAVAILABLE), ... }
}
```

没有 agent 就没有会话可以审计，也没有界面可以路由，同样降级为拒。

## 十二、下一课

第 9 课讲提示词组装：系统提示词不是一段写死的字符串，是 `ctx.systemPrompt` 按作用域拼出来的。`ToolsService` 的构造函数已经露了一角——

```ts
ctx.systemPrompt.tools(({ scope, toolSet }) => {
  const executor = this.selectExecutor(scope)
  const description = executor.describe(this.definitions(scope, toolSet))
  return { ...description, knownNames: description.knownNames ?? [...this.view(scope).knownNames] }
})
```

工具列表只是提示词里的一个片段，还有别的片段。下一课看它们怎么排、怎么算缓存、怎么按 agent 变。

源码入口：`packages/core/system-prompt/src/`、`packages/context/`。
