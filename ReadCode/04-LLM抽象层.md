# 04 · LLM 抽象层

> **写作定位（分）**：`@opencode-ai/llm` 是 Session 引擎每次 turn 调用的 `llm.stream` 背后的抽象层。本篇拆解它的 Schema-first 设计、三层渐进式 API、Provider adapter 模型、prompt 缓存策略、三层 escape hatch 与未来 `@opencode-ai/ai` 的演进方向。

## 一、LLM 包要解决的问题

不同 LLM provider（OpenAI、Anthropic、Google、Bedrock、Azure…）的 API 差异巨大：消息格式、工具调用结构、流式事件、缓存机制、reasoning 字段都不同。如果让上层（Session Runner）直接面对这些差异，代码会被 provider 怪癖淹没。

`@opencode-ai/llm` 的目标是：**提供一套 typed 的 request / response / event / tool 语言，把 provider 差异封装在 adapter 里，不污染调用代码**。

### 概念配图

![LLM 抽象层：统一语言与 provider adapter](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=A%20funnel%20diagram%3A%20top%20wide%20opening%20shows%20multiple%20provider%20logos%20as%20abstract%20shapes%20(OpenAI%2C%20Anthropic%2C%20Google%2C%20Bedrock)%20flowing%20down%20through%20a%20funnel%20into%20a%20single%20uniform%20typed%20stream%20at%20the%20bottom%20labeled%20as%20a%20clean%20pipe.%20Side%20arrows%20show%20escape%20hatches.%20Minimal%20technical%20illustration%2C%20gradient%20purple%20to%20blue%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：多个 provider 的差异请求从顶部进入「漏斗」，被各自的 adapter 归一化为底部统一的 typed 流。右侧三个逃逸舱（generation / providerOptions / http）让高级调用者在必要时绕过抽象直连 provider 怪癖。这种「默认统一、必要时逃逸」是 LLM 包的核心设计哲学。

## 二、核心域模型

`DESIGN.md` 定义了一套清晰的域模型，描述一次模型调用的生命周期：

```mermaid
flowchart LR
    PD["Provider Definition<br/>不可变声明式"]
    CP["Configured Provider<br/>绑定凭证/端点"]
    MODEL["Model<br/>进程本地可执行"]
    REQ["Request<br/>可移植输入"]
    TURN["Provider Turn<br/>单次请求+响应"]
    RUN["Model Run<br/>一次或多次 turn"]
    RESULT["TurnResult / GenerateResult"]
    PROTO["Protocol<br/>provider-wire 契约"]

    PD --> CP
    CP --> MODEL
    MODEL --> REQ
    REQ --> TURN
    TURN --> RUN
    RUN --> RESULT
    PROTO -.可 patch.-> TURN
```

> **图示说明**：从 Provider Definition（声明式）到 Configured Provider（绑凭证）到 Model（可执行）到 Request（可移植输入）到 Provider Turn（单次请求响应）到 Model Run（多次 turn）到 Result。Protocol 是 provider-wire 契约，公开可 patch 但实验性。这条链路把「声明」「配置」「执行」「结果」清晰分层。

### 四层渐进式 API

`DESIGN.md` 把 API 分成四层，由简到繁：

| 层 | API | 用途 |
|----|-----|------|
| 1 | `LLM.generate` / `LLM.stream` | 完整 Model Run（含本地工具循环，默认 `stopWhen: StopWhen.turnCount(20)`） |
| 2 | `LLM.generateTurn` / `LLM.streamTurn` | 单次 Provider Turn |
| 3 | 模型默认值、call options、hooks、provider 配置 | 高级控制 |
| 4 | 实验性 provider 定义与 protocol 创作 | 自定义 provider |

OpenCode 作为持久运行时，用的是 **第 2 层 `generateTurn`/`streamTurn`**，自管持久化、工具结算、续跑——这与 Session 引擎「每轮一次 `llm.stream`、续跑前重载 history」的约束完全契合。

> 注意：当前 `@opencode-ai/llm` 的 `LLM.generate` 是「单 turn」语义；`DESIGN.md` 描述的 `@opencode-ai/ai`（拟取代包）把 `generate` 改为「完整 run」。这是 pre-1.0 clean-break 演进，详见末节。

## 三、顶层 API

`README.md` 列出的当前顶层 API：

| 构造 | 作用 |
|------|------|
| `LLM.request({...})` | 构建 provider-neutral `LLMRequest` |
| `LLM.generate` / `LLM.stream` | 执行（re-export 自 `LLMClient`） |
| `Message.user / assistant / tool` | 消息构造器 |
| `Model.make` | 模型构造器 |
| `ToolCallPart.make` / `ToolDefinition.make` | 工具调用部分与工具定义 |
| `LLMClient.prepare(request)` | 仅编译请求、不发请求（用于检查/转换） |
| `LLMEvent.is.*` | 事件类型守卫 |

基于 Effect，方法返回 `Effect` / `Stream`，需提供 `LLMClient.layer`。

## 四、Provider Adapter 模型

### Route 与 Protocol 的分工

`README.md` 强调两个概念：

- **Route**：拥有 endpoint / auth / framing。新增一个模型通常只需 5-15 行 `Route.make({ protocol, endpoint, auth, framing, ... })`。
- **Protocol**：拥有 body 构造与流解析。

```mermaid
flowchart LR
    subgraph Facade["Provider Facade"]
        CONF["configure(...)<br/>配端点/auth/部署"]
        MODELSEL["model(id)<br/>选模型"]
    end
    subgraph Route["Route（每 provider）"]
        EP["endpoint"]
        AUTH["auth"]
        FRAME["framing"]
    end
    subgraph Protocol["Protocol"]
        BODY["body 构造"]
        PARSE["流解析"]
    end
    subgraph Providers["内置 Providers"]
        P1["OpenAI"]
        P2["Anthropic"]
        P3["Google"]
        P4["Bedrock"]
        P5["Azure"]
        P6["Cloudflare"]
        P7["GitHub Copilot"]
        P8["OpenRouter"]
        P9["xAI"]
        P10["OpenAI-compatible helpers<br/>DeepSeek/Cerebras/Groq/..."]
    end

    Facade --> Route
    Route --> Protocol
    Providers --> Facade
```

> **图示说明**：Provider Facade 先 `configure` 再 `model(id)` 选模型。每个 provider 由 Route（端点/认证/帧）+ Protocol（body 构造/流解析）组成。内置覆盖主流 provider，外加 OpenAI-compatible helper 适配大量小厂。新增 provider 只需写 Route + Protocol，不动核心。

## 五、Prompt 缓存策略

缓存是 LLM 包的一大亮点。默认 `cache: "auto"`，在三个位置放断点：

```mermaid
flowchart TB
    TOOLS["最后一个 tool 定义"]
    SYS["最后一个 system part"]
    USER["最新 user message"]
    BP["cache 断点 x3"]

    TOOLS --> BP
    SYS --> BP
    USER --> BP
    BP --> PROVIDER{provider}
    PROVIDER -->|"Anthropic"| CC["cache_control<br/>4 断点上限"]
    PROVIDER -->|"Bedrock"| CP["cachePoint"]
    PROVIDER -->|"OpenAI/Gemini"| IMPLICIT["隐式缓存 no-op"]
```

> **图示说明**：`cache: "auto"` 在「最后一个 tool 定义、最后一个 system part、最新 user message」放 3 个断点。Anthropic 发 `cache_control`（4 断点上限）、Bedrock 发 `cachePoint`、OpenAI/Gemini 走隐式缓存（断点为 no-op）。可用 `cache: "none"` 或细粒度策略关闭。这与 Session 引擎的 Context Epoch（不可变 baseline 作为 provider-cache 前缀）配合，让缓存命中率最大化。

## 六、三层 Escape Hatch

当统一抽象不够用时，LLM 包提供三层由轻到重的逃逸：

| 层 | 机制 | 用途 |
|----|------|------|
| 1 | `generation` | 可移植的采样/输出 knobs（temperature、maxTokens 等） |
| 2 | `providerOptions: { <provider>: {...} }` | facade 类型化的 provider 专属选项 |
| 3 | `http: { body, headers, query }` | 最后手段：对序列化请求体的 overlay |

设计原则：**能用第 1 层就别用第 2 层，能用第 2 层就别用第 3 层**。第 3 层是「最后手段」，会绕过所有归一化。

## 七、Hooks（设计中的五阶段）

`DESIGN.md` 提出五个命名阶段的 hooks，按 `provider → model → call` 顺序组合：

1. **canonical request** — 规范化请求
2. **provider-native body** — provider 原生 body
3. **prepared transport request** — 准备好的传输请求
4. **normalized event** — 归一化事件
5. **error** — 错误

Hooks 让高级调用者能在每个阶段检查/转换/替换，而不必 fork 整个 adapter。

## 八、错误模型

`DESIGN.md` 强调：错误用 **tagged domain union**，而非单一 `LLMError`：

- `AuthenticationError`
- `UnsupportedCapabilityError`
- `ToolBindingError`
- `TransportError`
- ……

这让调用方可以精确 match 错误类型并采取不同策略（重试、换 provider、提示用户重认证等）。

## 九、当前包 vs 未来 `@opencode-ai/ai`

`DESIGN.md` 是 pre-1.0、clean-break 的设计草案，描述拟取代当前 `@opencode-ai/llm` 的 `@opencode-ai/ai` 包。关键迁移点：

| 当前 `@opencode-ai/llm` | 未来 `@opencode-ai/ai` |
|--------------------------|------------------------|
| `LLM.generate` = 单 turn | `LLM.generate` = 完整 run（含本地工具循环） |
| `LLMClient.layer` 显式提供 | 移除 `LLMClient.layer` |
| `Route` 顶层可见 | `Route` 隐藏到 `Model` 之后 |
| 工具定义与执行混合 | `Tool.make`（含 execute）与 `Tool.definition`（仅可序列化）分离 |
| 结构化输出独立操作 | `generate` 的 `output` 选项 |
| 单一 Effect 入口 | Effect 根 + `@opencode-ai/ai/promise` 子路径 |

`DESIGN.md` 末尾有完整迁移表。当前代码以 `@opencode-ai/llm` 为准，但理解 `@opencode-ai/ai` 的方向有助于把握演进意图。

## 十、使用案例

### 案例 1：单次生成（Effect）

```ts
import { Effect } from "effect"
import { LLM, LLMClient, Message } from "@opencode-ai/llm"

const program = Effect.gen(function* () {
  const request = LLM.request({
    model: "anthropic/claude-sonnet-4",
    messages: [Message.user({ text: "用一句话解释 Effect 的 Layer" })],
  })
  const result = yield* LLM.generate(request)
  return result
})

Effect.runPromise(program.pipe(Effect.provide(LLMClient.layer)))
```

### 案例 2：流式 + 工具（Session Runner 风格）

```ts
import { Effect } from "effect"
import { LLM, LLMClient, Message, ToolDefinition, ToolCallPart } from "@opencode-ai/llm"

const getWeather = ToolDefinition.make({
  name: "get_weather",
  description: "获取某城市天气",
  input: { city: "string" },
})

const program = Effect.gen(function* () {
  const request = LLM.request({
    model: "openai/gpt-4o",
    messages: [Message.user({ text: "北京今天天气怎么样？" })],
    tools: [getWeather],
    cache: "auto", // 默认开启 prompt 缓存
  })
  // streamTurn = 单次 Provider Turn（OpenCode 持久运行时用这个）
  const stream = LLM.streamTurn(request)
  yield* Effect.forEach(stream, (event) =>
    Effect.sync(() => {
      if (LLMEvent.is.toolCall(event)) {
        // 结算工具调用，投影结果到 durable history
      }
    }),
  )
})

Effect.runPromise(program.pipe(Effect.provide(LLMClient.layer)))
```

> 这正是 Session Runner 每个 turn 做的事：构建 request、一次 stream、结算工具、投影到 history、判断续跑。

### 案例 3：用 escape hatch 传 provider 专属选项

```ts
const request = LLM.request({
  model: "anthropic/claude-sonnet-4",
  messages,
  // 第 2 层：facade 类型化的 provider 选项
  providerOptions: {
    anthropic: { thinking: { type: "enabled", budget_tokens: 8000 } },
  },
})
```

## 十一、本篇小结（分）

`@opencode-ai/llm` 的核心价值是 **用一套 typed 语言屏蔽 provider 差异，同时保留三层逃逸让高级调用者能直连怪癖**。它与 Session 引擎的契约是「单 turn、一次 stream、可缓存、可结算」——这正是持久运行时所需的颗粒度。

未来 `@opencode-ai/ai` 会把 `generate` 升级为完整 run（含本地工具循环），但 OpenCode 作为持久运行时会继续用 `generateTurn`/`streamTurn` 自管编排，因为它的持久化、中断、恢复语义比内存 tool loop 更强。

下一篇我们离开 LLM 抽象，去看 OpenCode 如何把领域能力通过 HTTP 契约暴露给前端与嵌入者——Protocol / Server / Client / SDK 的网络契约层。

---

**导航**：[← 03 · Session 引擎](./03-Session引擎.md) ｜ [05 · 网络契约层 →](./05-网络契约层.md)
