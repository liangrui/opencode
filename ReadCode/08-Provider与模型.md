# 08 · Provider 与模型

> **写作定位（分）**：OpenCode 支持 30+ 个 LLM provider。本篇拆解 Provider ID schema、Provider 配置结构、models.dev 集成、Catalog 的多源汇聚、Policy 控制，以及 Model Request Options 与 Generation Controls 的分离。

## 一、Provider 体系全景

OpenCode 的 Provider 体系分三层：

1. **`@opencode-ai/llm` 的 Route + Protocol adapter**（见 04 篇）：屏蔽 provider wire 差异。
2. **`@opencode-ai/core/plugin/provider/` 的 30+ provider 配置**：声明端点、认证、模型覆盖。
3. **Catalog**：从 config、models.dev、auth、插件多源汇聚可用模型。

### 概念配图

![Provider 体系三层：adapter、配置、Catalog 汇聚](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=Three%20layer%20stack%20diagram%3A%20bottom%20layer%20shows%20many%20small%20provider%20adapter%20boxes%20(anthropic%2C%20openai%2C%20google%2C%20bedrock)%2C%20middle%20layer%20shows%20provider%20configuration%20cards%20with%20endpoint%20and%20auth%20fields%2C%20top%20layer%20shows%20a%20catalog%20funnel%20merging%20config%2C%20models.dev%2C%20auth%2C%20plugins%20into%20one%20list.%20Arrows%20point%20up.%20Clean%20flat%20technical%20style%2C%20indigo%20and%20teal%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：Provider 体系三层。底层是 `@opencode-ai/llm` 的 Route+Protocol adapter（屏蔽 wire 差异）；中层是 `core/plugin/provider/` 的 30+ provider 配置（声明端点/认证/模型覆盖）；顶层是 Catalog，从 config、models.dev、auth、插件多源汇聚成统一模型列表。三层分工：adapter 管「怎么发请求」，配置管「连哪个端点」，Catalog 管「有哪些可用模型」。

## 二、Provider ID 与配置

### Provider ID Schema

`specs/v2/provider-model.md` 定义 Provider ID 为 **branded string**，内置值包括：

`opencode` / `anthropic` / `openai` / `google` / `google-vertex` / `amazon-bedrock` / `azure` / `xai` / `groq` / `mistral` / `cohere` / `perplexity` / `cerebras` / `deepinfra` / `togetherai` / `vercel` / `alibaba` / `openrouter` / `github-copilot` / `gitlab` / `cloudflare-workers-ai` / `cloudflare-ai-gateway` / `snowflake-cortex` / `sap-ai-core` / `venice` / `nvidia` / `kilo` / `llmgateway` / `gateway` / `zenmux` / `dynamic` / `openai-compatible`。

branded ID 保证类型安全——`Provider.ID` 不能误传成普通 string。

### Provider 配置结构

`provider.ts`（25 行）从 schema re-export Provider 相关类型：`ID` / `AISDK` / `Native` / `Api` / `Request` / `Info`。

`specs/v2/provider-model.md` 描述的 provider 配置涵盖：

- **OpenAIResponses / OpenAICompletions** 等 provider 专属配置结构。
- 端点（endpoint）、认证（auth）、部署（deployment）。
- 模型覆盖（model overrides）。

### 30+ Provider 适配

`core/src/plugin/provider/` 下每个 provider 一个文件，包括：anthropic、openai、google、google-vertex、amazon-bedrock、azure、xai、groq、mistral、cohere、perplexity、cerebras、deepinfra、togetherai、vercel、alibaba、openrouter、github-copilot、gitlab、cloudflare-workers-ai、cloudflare-ai-gateway、snowflake-cortex、sap-ai-core、venice、nvidia、kilo、llmgateway、gateway、opencode、zenmux、dynamic、openai-compatible。

`openai-compatible` 是一个 helper，让 DeepSeek、Fireworks 等兼容 OpenAI API 的小厂快速接入。

## 三、Catalog：多源汇聚

`catalog.ts` 是模型 Catalog，从多个来源汇聚可用模型。`specs/v2/catalog-config-plugin-lifecycle.md` 比较了 provider/model 输入存放位置与 catalog 状态变更可见性，当前选 **option B：replayable Location-scoped Catalog transforms**。

### 多源汇聚

```mermaid
flowchart LR
    subgraph Sources["模型来源"]
        CONFIG["config<br/>opencode.json"]
        MODELSDEV["models.dev<br/>社区模型元数据"]
        AUTH["auth<br/>已认证 provider"]
        PLUGIN["插件<br/>自定义 provider/model"]
    end

    subgraph Catalog["Catalog（Location-scoped）"]
        INGEST["共享 ingestion adapter"]
        TRANSFORM["replayable transforms"]
        LIST["可用模型列表"]
    end

    Sources --> INGEST
    INGEST --> TRANSFORM
    TRANSFORM --> LIST
```

> **图示说明**：Catalog 从 config、models.dev、auth、插件四个来源汇聚模型。共享 ingestion adapter 把 legacy 与 models.dev 的 AI-SDK 形状选项分区路由。Catalog 是 Location-scoped 的，transform 可重放——config 编辑、policy 变更、插件激活/禁用等场景下，Catalog 状态变更可见性可控。

### 生命周期场景

`specs/v2/catalog-config-plugin-lifecycle.md` 列举的场景：

| 场景 | Catalog 行为 |
|------|--------------|
| 初始加载 | 从 config + models.dev + auth 汇聚 |
| config 变更 | replayable transform |
| models.dev 更新 | 合并新元数据 |
| auth 变更 | 新认证 provider 的模型可见 |
| 插件激活 | 插件定义的 provider/model 进入 |
| 插件禁用 | 移除 |
| policy 变更 | 按 policy 过滤 |

## 四、Policy：控制是否允许

`specs/v2/provider-policy.md` 定义 Policy 是「控制命名资源操作是否允许」的机制，首个消费者是 `provider.use`。

### 语义

- `providers` 描述端点 / 选项 / 模型覆盖。
- `experimental.policies` 决定是否允许。
- **可正确配置 + 有凭证但仍被策略拒绝**——策略是独立的一道闸。
- 取代 legacy `enabled/disabled_providers`。
- 支持通配符。
- **用户策略覆盖仓库策略**。
- **最后匹配胜出**（last match wins）。

```mermaid
flowchart LR
    REQ["provider.use 请求"] --> MATCH["按顺序匹配 policy 规则"]
    MATCH --> RULE1["仓库 policy 规则"]
    MATCH --> RULE2["用户 policy 规则<br/>覆盖仓库"]
    RULE1 --> DECIDE
    RULE2 --> DECIDE["最后匹配胜出"]
    DECIDE --> ALLOW{允许?}
    ALLOW -->|是| USE["使用 provider"]
    ALLOW -->|否| DENY["策略拒绝<br/>（即使配置+凭证都 OK）"]
```

> **图示说明**：Policy 求值。`provider.use` 请求按顺序匹配 policy 规则，用户策略覆盖仓库策略，最后匹配的规则胜出。即使 provider 配置正确且有凭证，仍可能被策略拒绝——策略是独立闸门。

## 五、Model Request Options 与 Generation Controls 分离

`CONTEXT.md` 强调三个 Catalog 域分离：

| 域 | 性质 | 例子 |
|----|------|------|
| **Generation Controls** | provider 中立的采样与输出控制 | temperature、maxTokens、stop |
| **Model Request Options** | provider 语义的模型设置 | Anthropic thinking、OpenAI reasoning |
| **Compatibility wire fields** | 兼容性请求体字段 | provider 怪癖字段 |

### 分离的好处

```mermaid
flowchart LR
    subgraph Catalog["Catalog 三个域"]
        GC["Generation Controls<br/>provider 中立"]
        MRO["Model Request Options<br/>provider 语义"]
        COMPAT["Compatibility fields<br/>provider 怪癖"]
    end

    subgraph Routing["路由"]
        ADAPTER["共享 ingestion adapter<br/>分区 legacy + models.dev AI-SDK 形状"]
    end

    subgraph LLM["@opencode-ai/llm"]
        GEN["generation knobs"]
        PO["providerOptions"]
        HTTP["http overlay"]
    end

    GC --> GEN
    MRO --> PO
    COMPAT --> HTTP
    Catalog --> ADAPTER
```

> **图示说明**：Catalog 把三个域分开。Generation Controls（provider 中立）映射到 LLM 包的 `generation` knobs（第 1 层 escape hatch）；Model Request Options（provider 语义）映射到 `providerOptions`（第 2 层）；Compatibility fields 映射到 `http` overlay（第 3 层）。共享 ingestion adapter 在 Catalog 入口分区 legacy 与 models.dev 的 AI-SDK 形状选项。这种分离让可移植的采样控制不被 provider 怪癖污染。

`CONTEXT.md` 明确：「Model Request Options remain provider-semantic through Catalog resolution. The Session runner maps them into the LLM package's provider-option namespace; the selected protocol adapter alone owns provider wire encoding」。

## 六、Native Continuation Metadata

`CONTEXT.md` 定义 **Native Continuation Metadata**：

> 附加到 assistant 内容、原生继续该内容所需的不透明 protocol 形状数据，如 reasoning signature 或 provider 托管的 item identifier。

规则：

- 留在 durable history。
- Provider-turn 投影 **仅** 在成功的精确 originating provider/model 匹配时包含它。
- 失败的 turn 与不兼容模型 **省略** 不透明元数据。
- 非空可见 reasoning 在模型切换后 **降级** 为普通 assistant 文本。
- 这个保守关系只有在 recorded provider 测试建立兼容性后才能放宽。

这是为了让「模型 A 产生的 reasoning，模型 B 能否继续」这件事可预测、可测试。

## 七、Credential 与 Account

### Credential（`credential.ts`）

Credential 服务管理 provider 认证凭证。支持：

- API key
- OAuth（Google、GitHub Copilot、GitLab 等）
- 环境变量

`opencode` 主包集成了多个 auth 适配：`@openauthjs/openauth`、`@gitlab/opencode-gitlab-auth`、`opencode-poe-auth`、`google-auth-library`。

### Account（`account.ts`）

Account 服务管理用户账户，是 dumb container 形态。

### GitHub Copilot 集成

`core/src/github-copilot/` 有专门的子目录（含 `chat/`、`responses/tool/`），支持通过 GitHub Copilot 订阅使用模型。

## 八、使用案例

### 案例 1：配置 Anthropic

```jsonc
// opencode.jsonc
{
  "provider": {
    "anthropic": {
      "api_key": "{env:ANTHROPIC_API_KEY}",
      "model": {
        "claude-sonnet-4": { "name": "Claude Sonnet 4" }
      }
    }
  }
}
```

Catalog 汇聚后，`claude-sonnet-4` 可在 TUI 模型选择器里看到。

### 案例 2：用 Policy 禁用某 provider

```jsonc
{
  "provider": {
    "openai": { "api_key": "{env:OPENAI_API_KEY}" }
  },
  "experimental": {
    "policies": [
      { "match": "provider.use(openai)", "allow": false }
    ]
  }
}
```

即使配置正确且有凭证，openai 也被策略拒绝。

### 案例 3：OpenAI-compatible 接入 DeepSeek

```jsonc
{
  "provider": {
    "deepseek": {
      "api_base": "https://api.deepseek.com",
      "api_key": "{env:DEEPSEEK_API_KEY}",
      "type": "openai-compatible"
    }
  }
}
```

DeepSeek 通过 `openai-compatible` helper 接入，自动复用 OpenAI 的 Route + Protocol。

### 案例 4：模型切换保留 Epoch

用户在 Session 中途从 Claude 切到 GPT-4o：

- 当前 Context Epoch **保留**，时序对话历史保留。
- 新选择应用到 **下一个** provider turn。
- Claude 产生的 reasoning signature 在 GPT-4o turn 投影时 **省略**（不兼容模型）。
- 非空可见 reasoning **降级** 为普通 assistant 文本。

## 九、本篇小结（分）

Provider 与模型体系的设计核心是 **多源汇聚 + 三域分离 + 独立策略闸**：

1. **多源汇聚**：Catalog 从 config、models.dev、auth、插件汇聚，replayable Location-scoped transform。
2. **三域分离**：Generation Controls（中立）/ Model Request Options（语义）/ Compatibility fields（怪癖）分开，映射到 LLM 包三层 escape hatch。
3. **独立策略闸**：Policy 是独立闸门，最后匹配胜出，用户覆盖仓库，即使配置+凭证 OK 也可拒绝。
4. **Native Continuation 保守**：模型切换时 reasoning 元数据省略或降级，只有 recorded 测试证明兼容才放宽。

这套设计让 OpenCode 能支持 30+ provider 而不让 provider 怪癖污染核心，同时保留细粒度的策略控制。下一篇离开后端，进入前端——TUI / App / Desktop 三种交互入口。

---

**导航**：[← 07 · 工具与 Agent](./07-工具与Agent.md) ｜ [09 · TUI 与前端 →](./09-TUI与前端.md)
