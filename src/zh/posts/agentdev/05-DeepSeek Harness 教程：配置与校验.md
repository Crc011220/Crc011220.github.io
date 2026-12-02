---
icon: pen-to-square
date: 2026-11-25
category:
  - Learning Records
tag:
  - Notes
---

# 05 · 配置：cordis.yml 里的 config 怎么校验

> DeepSeek Harness 教程 · 第 5 课
> 上一课：[04 · 事件：插件之间怎么互相通知](<./04-DeepSeek Harness 教程：事件与分发模式.md>)
> 前置：[00 · 读源码够用的 TypeScript 语法](<./00-DeepSeek Harness 教程：TypeScript 前置语法.md>)

第 1 课的心跳插件已经用过 `config` 了，但只是用了，没讲清楚它怎么被校验。这课补上。

## 一、最简单的可配置插件

```ts
import type { Context } from '@deepseek-ai/cordis'
import Schema from '@deepseek-ai/schemastery'

export const name = 'config-demo'

export interface Config {
  greeting: string
  targets: string[]
}

export const Config: Schema<Config> = Schema.object({
  greeting: Schema.string().default('Hello'),
  targets: Schema.array(String).default(['world']),
})

export function apply(ctx: Context, config: Config) {
  console.log('[收到的 config]', JSON.stringify(config))
  for (const target of config.targets) {
    console.log(`${config.greeting}, ${target}!`)
  }
}
```

配 `cordis.yml`，只给 `targets`：

```yaml
- name: './config-demo.ts'
  config:
    targets: ['alpha', 'beta']
```

实跑：

```
[收到的 config] {"greeting":"Hello","targets":["alpha","beta"]}
Hello, alpha!
Hello, beta!
```

**注意第一行：`apply` 收到的 `config` 里 `greeting` 已经有值了。** 我只传了 `targets`，但 `apply` 拿到的是补全后的完整对象。

这是 Cordis 的约定：**`apply` 永远收到完整且经过校验的配置，绝不会收到不完整的东西。** 所以你在 `apply` 里不用写任何 `config.xxx ?? 默认值` 的防御代码。

对比第 1 课那个心跳插件，我当时写的是：

```ts
const interval = config.intervalMs ?? 1000
```

那是**错的示范**。既然 schema 能声明默认值，就不该在业务代码里手动兜底。兜底逻辑集中在 schema，一处改，处处生效。

## 二、Config 为什么写两遍

```ts
export interface Config {         // ① TypeScript 接口：给编译器和 IDE 看
  greeting: string
  targets: string[]
}

export const Config: Schema<Config> = Schema.object({   // ② 运行时 schema：给 Cordis 看
  greeting: Schema.string().default('Hello'),
  targets: Schema.array(String).default(['world']),
})
```

同名，但一个在类型层，一个在值层。TypeScript 允许这样——**类型和值是两个命名空间**，可以共用一个名字。

为什么要两个？

| | 接口 | schema |
|---|---|---|
| 存在时间 | 编译期 | 运行时 |
| 干什么 | 让你写 `config.greeting` 时有提示 | 真的检查 yml 里传了什么 |
| 谁用 | 你 | Cordis |

只写接口 → 类型有了，但 yml 里写错类型没人管，运行时炸。
只写 schema → 校验有了，但 `config.greeting` 没有类型提示。

**两个都要写。** 这是 Cordis 插件最啰嗦的地方，也是官方文档强调的「导出的 `Config` 既是 TypeScript 接口，也是同名的运行时 schema」。

还有一个细节：`Schema.object({...})` 里的字段定义要和接口**手工保持一致**。改了接口忘了改 schema，或者反过来，类型检查不会报错（因为 `Schema<Config>` 只是断言，不验证两者匹配）。这是这套机制的真实缺陷。

## 三、写错了会怎样

这是本课最重要的部分。我用 `config-test.ts` 直接测了 schemastery 六种输入，实跑结果：

| 输入 | 结果 |
|---|---|
| `{ targets: ['a','b'] }` | ✓ `{"greeting":"Hello","targets":["a","b"]}` |
| `{ targets: 'not-an-array' }` | ✗ `$.targets expected array but got not-an-array` |
| `{ targets: [1, 2] }` | ✗ `$.targets[0] expected string but got 1` |
| `{ targets: ['x'], unknownField: 123 }` | ✓ `{"greeting":"Hello","targets":["x"],"unknownField":123}` |
| `{}` | ✓ `{"greeting":"Hello","targets":["world"]}` |
| `{ greeting: 123, targets: [] }` | ✗ `$.greeting expected string but got 123` |

三个结论：

**① 报错路径非常精确。** 不只是"类型错了"，而是 `$.targets[0]`——哪个字段、哪个下标、期望什么、实际是什么。数组元素类型都能查出来。

**② 不做类型隐式转换。** 数字 `123` 不会被转成字符串 `"123"`，直接报错。这点比 Spring 的宽松转换更安全，但也意味着 yml 里要写对引号。

**③ 空配置完全合法。** 全部走默认值。所以一个插件可以配成 `- name: './x.ts'` 什么都不给，只要 schema 里每个字段都有 `default()`。

## 四、一个坑：多余字段不报错，而且被保留

看上面第 4 行：传了 `unknownField: 123`，schema 里根本没这个字段，结果**既没报错，也没被剔除**，原样传给了 `apply`。

这意味着：

```yaml
- name: './config-demo.ts'
  config:
    targts: ['a']        # 拼错了 targets
```

不会报错。插件照常启动，用的还是默认值 `['world']`，而你以为自己配了 `['a']`。

**这是配置类 bug 最难查的一种**——不报错，行为不对，而且拼写错误在 yml 里没有任何高亮提示。

防御办法：只在自己的代码里严格用 `config.xxx`，别在 yml 里写 schema 没声明的字段。另外可以在 `apply` 开头打一行日志把收到的 config 全量打印，一眼能看出多没多东西。

## 五、为什么有时候看不到报错

在 Cordis 里跑非法配置时，我遇到的第一个现象是：**完全静默，退出码 0，什么错误都没有。**

原因在启动器。`vendor/cordis/bin.js` 只有三件事：

```js
const ctx = new Context()
await ctx.plugin(Loader)
await ctx.loader.create({ name: '@deepseek-ai/cordis-plugin-include', config: { path: './cordis.yml' } })
```

**它没装 console logger。** 所以配置校验失败后，插件进 `FAILED` 状态，错误被 `ctx.logger.error()` 记录下来——但没有任何东西把它输出到终端。

自己写一个带 logger 的启动器就能看到：

```js
import { Context } from '@deepseek-ai/cordis'
import Loader from '@deepseek-ai/cordis-plugin-loader'
import LoggerConsole from '@deepseek-ai/cordis-plugin-logger-console'
import { pathToFileURL } from 'node:url'

const ctx = new Context()
ctx.baseUrl = pathToFileURL(process.cwd()).href + '/'
await ctx.plugin(Loader)
await ctx.plugin(LoggerConsole)
await ctx.loader.create({
  name: '@deepseek-ai/cordis-plugin-include',
  config: { path: './cordis.yml' },
})
```

同样的非法配置，这次的输出：

```
[E] config-demo ValidationError: invalid config:
      - $.targets expected array but got not-an-array (at targets, .../cordis.yml:3:14)
```

**注意最后那段 `cordis.yml:3:14`**——文件名、行号、列号全给了。定位错误不用猜。

这个启动器一共 12 行，也顺便说明了 `bin.js` 的本质：**根 Context + loader + include 装一个 yml，就这三件事。** 官方那个 `bin.js` 也是这么写的，只少了 logger。

## 六、`!!js`：在配置里写表达式

配置值不一定写死，可以用 `!!js` 标签写表达式，加载时求值：

```yaml
- name: './config-demo.ts'
  config:
    greeting: !!js process.env.DEMO_GREETING ?? 'Fallback'
    targets: ['x']
```

实跑两种环境：

```
=== 不设环境变量 ===
[收到的 config] {"greeting":"Fallback","targets":["x"]}

=== 设 DEMO_GREETING=Yo ===
[收到的 config] {"greeting":"Yo","targets":["x"]}
```

用途很实际：同一份配置，开发环境和生产环境用不同值，不用改文件。

**限制**：`!!js` 只在两个地方有效——`config` 块内部，和条目的 `disabled` 字段。

`disabled` 这个特别有用，可以按平台门控：

```yaml
- name: './some-windows-only.ts'
  disabled: !!js process.platform !== 'win32'
```

在 Mac 上直接跳过这一行。其余元数据（`name`、`id`、`inject`）不能写表达式，只能是静态值。

## 七、schemastery 常用 API

Cordis 接受任何 [Standard Schema](https://standardschema.dev/) 验证器，但 dsh 全用 schemastery（`vendor/schemastery`，上游是 `shigma/schemastery`）。

常用写法：

```ts
Schema.string()                        // 字符串
Schema.number()                        // 数字
Schema.boolean()                       // 布尔
Schema.array(String)                   // 字符串数组
Schema.dict(Schema.string())           // 字典，值都是字符串
Schema.object({ a: ..., b: ... })      // 对象

Schema.string().default('hi')          // 默认值
Schema.number().min(0).max(100)        // 数值范围
Schema.string().description('说明')     // 给 UI 表单用的说明
Schema.union([Schema.string(), Schema.number()])   // 联合类型
```

`description()` 不是装饰性的——dsh 的设置界面会根据它生成表单，`default()` 决定表单里的初始值。**所以 schema 既是校验器，也是配置界面的数据源。**

## 八、真实例子：spill-policy 的 Config

`packages/spill/spill-policy/src/index.ts`，第 1 课见过，这里看它的配置部分：

```ts
/** Optional result-retention budget. */
export interface Config {
  /** 保留结果里的最大估算 token 数，含图片描述和省略提示。不传则不启用保留。 */
  maxInlineTokens?: number
}

export const Config: z<Config> = z.object({ maxInlineTokens: z.number() })
```

注意三点：

**① `maxInlineTokens?: number` 是可选的**（`?`）。schema 里 `z.number()` 没给 default，所以不传就是 `undefined`。

**② `apply` 第一件事就是判断它有没有值：**

```ts
export function apply(ctx: Context, config: Config): void {
  const cap = config.maxInlineTokens
  if (cap === undefined) return
  ...
}
```

**不配置这个插件就完全不干活。** 这是"可选功能插件"的标准写法——配置文件里挂了它，但没给参数，等于没启用。

**③ 它自己校验了取值范围**，schema 只保证是数字：

```ts
if (!Number.isSafeInteger(cap) || cap < 0) {
  throw new Error(`spill-policy: maxInlineTokens must be a non-negative integer (got ${cap})`)
}
```

因为 `z.number()` 接受 `1.5` 和 `-1`，业务上不合法。**schema 管类型，业务管语义**，两层都要。

## 九、volatile 字段：改了不用重挂

这个特性比较新（dsh 的 V22 补丁），一句话说清用途：

**普通配置改了，插件会卸载重挂（走完整个生命周期）。volatile 字段改了，只更新一个引用，插件不动。**

```ts
export const Config = Schema.object({
  greeting: Schema.string().default('Hello').volatile(),
})

export function apply(ctx: Context, config: ReturnType<typeof Config>) {
  ctx.on('loader/volatile-update', () => {
    console.log(config.greeting.get())     // 注意 .get()
  })
}
```

加了 `.volatile()` 之后，`config.greeting` 不再是一个字符串，而是一个**引用对象**，要 `.get()` 取值。改配置时引用内部的值变了，插件收到 `loader/volatile-update` 事件，但不会卸载重挂。

什么时候用？**状态很贵的插件。** 比如一个已经建立了连接、缓存了一堆东西的插件，改个日志级别不想重启它。

什么时候别用？**大部分时候。** volatile 的语义很绕——你只能在单次操作内保存读到的值，不能跨操作缓存；函数、类实例、循环引用都会被拒绝。**除非你真的需要避免重挂，否则老老实实用普通字段。**

## 十、本课涉及的 TypeScript 语法

| 写法 | 含义 |
|---|---|
| `export interface Config {...}` 和 `export const Config = ...` 同名 | 类型和值是两个命名空间，可以重名。这不冲突 |
| `maxInlineTokens?: number` | `?` 表示可选，值可能是 `undefined` |
| `Schema<Config>` | 泛型，声明这个 schema 产出 `Config` 类型 |
| `Schema.array(String)` | 传的是 `String` **构造函数本身**，不是字符串 `'String'` |
| `ReturnType<typeof Config>` | 取 `Config` 这个值的返回类型。volatile 那段用它替代手写接口 |
| `config.greeting.get()` | volatile 字段是引用对象，`.get()` 才拿到当前值 |

`Schema.array(String)` 这个容易写错。传的是 JavaScript 内置的 `String` 构造函数（没有引号），表示"数组元素是字符串"。

## 十一、自测

1. `apply` 收到的 config 一定是完整的吗？靠什么保证？
2. 为什么 `interface Config` 和 `const Config` 能同名不冲突？
3. yml 里拼错字段名，会发生什么？怎么防？
4. 为什么在 `bin.js` 下看不到配置校验错误？
5. `!!js` 能写在哪两个地方？

先自己答一遍，再往下对答案。第 3 题最容易吃亏。

### 答案

**第 1 题：`apply` 收到的 config 一定完整吗？**

**一定完整。** 靠 schema 的 `default()` 补全。

流程是：yml 里的 `config` 块先经过 schema 校验 → 缺的字段用默认值填上 → 全部通过才启动插件 → `apply(ctx, config)` 拿到的是补全后的对象。

实测：

```yaml
config:
  targets: ['alpha', 'beta']
```

```
[收到的 config] {"greeting":"Hello","targets":["alpha","beta"]}
```

我只传了 `targets`，但 `greeting` 已经有值了。

**推论**：`apply` 里不该写任何 `config.xxx ?? 默认值` 的兜底代码。默认值统一放 schema，一处改处处生效。

（第 1 课那个心跳插件我写了 `config.intervalMs ?? 1000`，那是错误示范。）

**第 2 题：为什么 `interface Config` 和 `const Config` 能同名？**

因为 **TypeScript 有两个独立的命名空间**：类型空间和值空间。

```ts
export interface Config { ... }              // 类型空间
export const Config: Schema<Config> = ...    // 值空间
```

`interface` 只存在于类型空间（编译后消失），`const` 只存在于值空间（编译后保留）。两者不冲突。

同名的好处是**导入方只需要一个名字**：

```ts
import { Config } from './config-demo.ts'
// 当类型用：function f(c: Config)
// 当值用：Config({ ... })
```

**代价**：接口和 schema 的字段要手工保持一致，改了一个忘改另一个，**类型检查不会报错**——`Schema<Config>` 只是断言，不验证 schema 内部字段和接口匹配。这是这套机制的真实缺陷，只能靠自觉。

**第 3 题：拼错字段名会发生什么？怎么防？**

**不报错，字段被原样保留，而且插件用的是默认值。**

实测（第 5 课的 `config-test.ts`）：

```
{ targets: ['x'], unknownField: 123 }
  →  {"greeting":"Hello","targets":["x"],"unknownField":123}
```

`unknownField` 既没被拒绝，也没被剔除，直接传进去了。

所以 yml 里写成 `targts`（少个 e），插件照常启动，用的还是默认的 `['world']`，而你以为配上了 `['a']`。

**这是配置类 bug 最难查的一种**：不报错、行为不对、yml 里也没高亮。

**怎么防**：

1. `apply` 开头把收到的 config 全量打印一行，多出来的字段一眼能看见
2. 别在 yml 里写 schema 没声明的字段
3. 关键配置项在 `apply` 里做一次业务校验（比如数组长度、取值范围），越界就抛错

第 3 条是 dsh 自己的做法——`spill-policy` 就用 `Number.isSafeInteger(cap) || cap < 0` 检查了一遍，因为 schema 只保证是数字。

**第 4 题：为什么在 `bin.js` 下看不到配置校验错误？**

因为 `vendor/cordis/bin.js` **没装 console logger**。

它只做三件事：建根 Context、挂 Loader、让 Loader 读 yml。没有 `@deepseek-ai/cordis-plugin-logger-console`，所以校验失败的 `ctx.logger.error()` 记下来了，但没人输出到终端。

现象就是：**完全静默，退出码 0**，看起来像什么都没发生。

自己写个启动器加上 logger 就能看到：

```js
await ctx.plugin(LoggerConsole)
```

输出立刻变成：

```
[E] config-demo ValidationError: invalid config:
      - $.targets expected array but got not-an-array (at targets, .../cordis.yml:3:14)
```

**精确到 `cordis.yml:3:14`**——文件名、行号、列号全给。

**实践建议**：自己搭环境时一定加 logger，否则配置错误会被静默吞掉，你会以为是插件逻辑问题。

**第 5 题：`!!js` 能写在哪两个地方？**

1. **`config` 块内部**

```yaml
config:
  greeting: !!js process.env.DEMO_GREETING ?? 'Fallback'
```

2. **条目的 `disabled` 字段**

```yaml
- name: './windows-only.ts'
  disabled: !!js process.platform !== 'win32'
```

`disabled` 那个特别实用——**整行按平台或环境门控**。在 Mac 上直接跳过，插件连加载都不加载。

**不能写的地方**：`name`、`id`、`inject` 这些元数据。它们必须是静态值，写表达式只会被当成普通字符串。

实测两种环境：

```
不设 DEMO_GREETING  → {"greeting":"Fallback"}
设 DEMO_GREETING=Yo → {"greeting":"Yo"}
```

用途：同一份配置文件，开发和生产用不同值，不用改文件。

## 十二、下一课

第 6 课讲组合：`cordis.yml` 不只是一个插件列表，它是一棵**插件树**。profile 是什么、bundle 是什么、patch 怎么按 id 覆盖某一层、HMR 怎么做到改配置不重启。

那是 dsh 把 61 个包组装成 `web` / `headless` / `sdk` 不同形态的机制，也是理解 `dsh --dump-config` 输出的前提。

实验文件：

- `probe/config-demo.ts` —— 可配置插件
- `probe/config-test.ts` —— schemastery 六种校验
- `probe/my-launcher.mjs` —— 带 logger 的启动器
