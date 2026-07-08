# 07 · 工具与 Agent

> **写作定位（分）**：工具系统让模型能真正读写文件、执行命令；Agent 定义了模型「以什么身份、用什么工具、遵循什么指令」工作。本篇拆解 V2 工具的单一 opaque 类型、ToolRegistry 的 materialize/settle 流程、Model Tool Output 的有界投影、权限模型，以及 build/plan/general 三个内置 Agent。

## 一、工具系统设计目标

模型调用工具的链路要解决：

1. **类型安全**：工具输入输出有 schema，模型调用与结果都类型化。
2. **可权限控制**：危险操作（写文件、跑命令）要能被策略与用户许可拦截。
3. **结果有界**：工具输出不能无限大塞进 history。
4. **执行与投影分离**：工具实际执行的结果，与喂回模型的投影，是两件事。
5. **统一契约**：内置工具、应用工具、插件工具、静态工具都用同一套构造器与执行契约。

`specs/v2/tools.md` 的解法是：**一个 opaque `Definition<Input, Output>` 类型，一个 `make` 构造器，一个 `ToolRegistry` 负责定义物化、调用结算、权限过滤**。

### 概念配图

![工具系统：定义、物化、结算、投影](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=A%20horizontal%20pipeline%20diagram%20with%20four%20stages%3A%20stage%201%20tool%20definition%20box%2C%20stage%202%20materialize%20gear%2C%20stage%203%20execute%20with%20permission%20shield%2C%20stage%204%20settle%20and%20project%20into%20a%20bounded%20output%20box%20with%20a%20small%20overflow%20bucket%20labeled%20managed%20file.%20Arrows%20flow%20left%20to%20right.%20Flat%20technical%20style%2C%20green%20and%20slate%20palette%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：工具调用四阶段流水线。① 工具定义（opaque `Definition<Input,Output>`）② materialize（物化为可执行定义）③ execute（带权限盾牌执行，返回 Output）④ settle（投影为有界 Model Tool Output，溢出部分进 Managed File）。前两阶段是「定义侧」，后两阶段是「执行侧」，权限横贯其中。

## 二、V2 工具的单一 opaque 类型

`specs/v2/tools.md` 定义了一个统一的 opaque 类型：

```ts
// 概念示意（非完整源码）
type Definition<Input, Output> = {
  description: string
  input: Schema<Input>
  output: Schema<Output>
  execute: (input: Input) => Effect<Output, ToolFailure>
  toModelOutput?: (output: Output) => ModelToolOutputShape
}
```

`Tool.make({...})` 构造器接收 `description / input / output / execute / toModelOutput?`。其中：

- `execute` 返回 `Effect<Output, ToolFailure>`——执行是 effectful 的，失败是 typed 的。
- `toModelOutput?` 是可选的语义化塑形——工具可以自定义如何把结果投影给模型。
- 应用工具、内置工具、静态插件工具 **共用同一构造器与执行契约**。

这与 `@opencode-ai/llm` 的 `Tool.make`（含 execute）与 `Tool.definition`（仅可序列化定义）分离的方向一致。

## 三、ToolRegistry（`registry.ts`，147 行）

ToolRegistry 是工具系统的中枢，职责：

| 职责 | 说明 |
|------|------|
| **materialize 定义** | 把工具定义物化为可执行形式 |
| **settle 调用** | 执行工具，把结果投影为有界 Model Tool Output |
| **权限过滤** | 按当前 Agent 与策略过滤可用工具 |
| **强制最终大小限制** | 工具可语义化塑形，但 Registry 强制最终大小上限 |

### Location-scoped 与 Host 级

`sdk-next` 的 `tools.register(...)` 用 Core 的 host 级 **ApplicationTools** 服务（host 的 Locations 共享），每个 Location 保留自己的 `ToolRegistry` 做 overlay / lookup / settlement。

```mermaid
flowchart TB
    subgraph Host["Host 级"]
        APPTOOLS["ApplicationTools<br/>host 的 Locations 共享"]
    end
    subgraph LocA["Location A"]
        REGA["ToolRegistry A<br/>overlay / lookup / settle"]
    end
    subgraph LocB["Location B"]
        REGB["ToolRegistry B<br/>overlay / lookup / settle"]
    end

    APPTOOLS --> REGA
    APPTOOLS --> REGB
    REGA --> PERMA["Location A 权限/文件系统"]
    REGB --> PERMB["Location B 权限/文件系统"]
```

> **图示说明**：ApplicationTools 是 host 级共享的工具注册源，每个 Location 的 ToolRegistry 在其上做 overlay。每个 Location 保留自己的权限与文件系统作用域——这是 `AGENTS.md`「Keep `SessionRunner`, model resolution, tool registry, permissions, and filesystem Location-scoped」约束的落地。

## 四、Model Tool Output 的有界投影

工具结果不能无限大塞进 history。`CONTEXT.md` 定义了完整的有界投影规则：

### 投影规则

```mermaid
flowchart TB
    EXEC["工具执行<br/>返回 Output"] --> SETTLE["ToolRegistry.settle"]
    SETTLE --> SHAPE{工具自定义塑形?}
    SHAPE -->|"是 toModelOutput"| CUSTOM["语义化塑形"]
    SHAPE -->|"否"| GENERIC["通用截断"]
    CUSTOM --> LIMIT{超限?}
    GENERIC --> LIMIT
    LIMIT -->|"否"| HISTORY["有界 Model Tool Output<br/>进 Session history"]
    LIMIT -->|"是"| SPLIT["保留首尾预览<br/>+ Managed File 路径"]
    SPLIT --> HISTORY
    SPLIT --> MANAGED["Managed Tool Output File<br/>临时可过期"]
```

> **图示说明**：工具执行后，`settle` 先让工具自定义塑形（可选 `toModelOutput`），否则通用截断（保留首尾）。然后按配置的最大行数或 UTF-8 字节（先到先限）强制最终上限。超限则 history 保留有界预览 + Managed File 路径，完整文本进 Managed File。

### 关键不变量

- **一个工具结算收到一个聚合文本限制**，用配置的最大行数或 UTF-8 字节（先到先限）。限制 provider 无关；token 压力归上下文组装与 compaction。
- 通用截断保留输出的 **首与尾**。工具可在 Registry 强制最终限制前应用更有意义的策略。
- 截断的输出在 **有界 model 可见预览** 与 **typed managed 输出路径** 两处都标识完整文本位置。
- **Managed Tool Output File 是临时的**，可能过期。有界 Model Tool Output 才是 durable 可回放记录，文件不是。
- 保留 Managed File 失败 **不会** 把成功工具操作变成失败。Session 记录显式有损的有界输出（无路径），操作者收到存储失败诊断。
- 一旦工具操作成功，有界化其 Model Tool Output 与发布其 durable 结算形式一个 **中断安全的完成区**。原始超大成功永不先于后续修正发布。
- 结构化结果超限时：validated 结构化值对 Session 消费者 **不变**，model 回放用有界文本 JSON 预览 + 可选 managed 路径。
- 现有 tool-managed 输出路径 **存活** 于通用有界化。fallback 文件精确保留 Tool Registry 收到的完整投影文本，永不声称重建已被工具特定塑形丢弃的输出。
- Managed File 用全局唯一名在 **一个共享扁平目录**。绝对路径可被普通工具读取/搜索；其他绝对路径在 Location-scoped 文件系统权限之外。
- **Provider 执行的工具结果** 是 provider-native transcript 事实，在通用 Tool Registry 有界化之外。其上下文控制需 provider 感知的修剪或 compaction。

## 五、内置工具

`core/src/tool/` 下的内置工具：

| 工具 | 文件 | 行数 | 作用 |
|------|------|------|------|
| `bash` | `bash.ts` | 207 | Shell 命令执行（超时、输出截断、外部目录告警） |
| `edit` | `edit.ts` | 223 | 精确编辑（oldString/newString 替换 + diff 输出） |
| `read` | `read.ts` | 117 | 文件/目录读取（分页、图像） |
| `write` | `write.ts` | 101 | 文件写入 |
| `read-filesystem` | `read-filesystem.ts` | — | 文件系统作用域读取 |
| `glob` | `glob.ts` | — | 文件名 glob 匹配 |
| `webfetch` | `webfetch.ts` | — | 抓取 URL 内容 |
| `websearch` | `websearch.ts` | — | 网页搜索 |
| `todowrite` | `todowrite.ts` | — | 写待办列表 |
| `question` | `question.ts` | — | 向用户提问 |
| `apply-patch` | — | — | 应用 patch |

### edit 工具的精确语义（`edit.ts`）

`edit` 是最常用的工具之一。它的语义：

- 接收 `filePath` / `oldString` / `newString`。
- `oldString` 必须在文件中 **唯一**，否则失败（避免歧义替换）。
- 替换后输出 diff，让模型与用户看到变更。
- 若需替换多处，用 `replace_all`。

### bash 工具的安全语义（`bash.ts`）

`bash` 执行 shell 命令，关注点：

- 超时控制。
- 输出截断（大输出走 Model Tool Output 有界化）。
- 外部目录告警（命令在 Location 工作目录外操作时提示）。

## 六、权限模型

权限横贯工具系统。`CONTEXT.md` 与 `AGENTS.md` 的关键约束：

- **Local tool authorization 与 pending permission requests 保留发起该调用的 provider turn 的 effective agent**；后续 agent 切换 **不能** 改变该调用的策略。
- 权限是 Location-scoped 的（与 ToolRegistry、文件系统一致）。
- `permission.ts` + `policy.ts` 共同决定一个工具调用是否允许。

`specs/v2/provider-policy.md` 描述 Policy 是「控制命名资源操作是否允许」的机制，首个消费者是 `provider.use`。策略语义：

- `providers` 描述端点/选项/模型覆盖。
- `experimental.policies` 决定是否允许。
- 可正确配置 + 有凭证但仍被策略拒绝。
- 取代 legacy `enabled/disabled_providers`，支持通配符，用户策略覆盖仓库策略，**最后匹配胜出**。

## 七、Agent 系统

### 内置 Agent

OpenCode 内置三个 Agent（README）：

| Agent | 权限 | 用途 |
|-------|------|------|
| **build** | 全权（文件读写、命令执行） | 默认开发 Agent |
| **plan** | 只读（默认拒绝文件编辑，跑 bash 前问权限） | 分析与代码探索、规划变更 |
| **general** | 子代理 | 复杂搜索与多步任务，用 `@general` 调用 |

`Tab` 键在 build / plan 间切换。

### AgentV2 服务（`agent.ts`，111 行）

AgentV2 是 dumb container 服务，提供 `get / all / available / default / select / activate` 等 API。它持有当前激活的 agent 与可用列表，**不含业务逻辑**。

### Agent 与 System Context 的关系

`CONTEXT.md`：

- 所选 Agent 与模型在 provider turn 开始时 **采样**。该边界后接纳的变更应用到下个 turn，**不重启** 当前 turn。
- 所选 Agent 的 available-skill guidance 是一个 Context Source，在 Context Epoch 接纳前立即与 Location-wide registry source 组合。
- Agent 切换若改变 skill guidance，发一条 Mid-Conversation System Message 同时 **保留** 当前 baseline。
- Local tool authorization 保留发起调用的 provider turn 的 effective agent。

## 八、使用案例

### 案例 1：build Agent 编辑文件

```
用户：把 utils.ts 里的 foo 改成 bar
模型：调用 edit(filePath=utils.ts, oldString=foo, newString=bar)
  → 权限检查（build Agent 允许编辑）
  → 执行替换
  → settle：diff 投影为 Model Tool Output
模型：已修改 utils.ts，diff 如下…
```

### 案例 2：plan Agent 探索代码

```
用户（plan Agent）：这个项目怎么处理认证？
模型：调用 read(auth.ts) / glob(**/*.ts)
  → 权限检查（plan 允许读）
模型：调用 bash(grep -r "auth" ...)
  → 权限检查（plan 跑 bash 前问权限）
  → 用户批准
模型：分析结果…
```

### 案例 3：超大输出

```
模型：调用 bash(npm test)
  → 输出 50000 行
  → settle：超限
  → history 保留首 200 行 + 尾 200 行预览 + Managed File 路径
  → 完整输出进 Managed File
模型：测试失败，详见 [managed output path]...
```

## 九、本篇小结（分）

工具与 Agent 系统的设计可以归结为「**统一契约 + 作用域 + 有界投影**」：

1. **统一契约**：一个 opaque `Definition<Input,Output>` + `make` 构造器，覆盖内置/应用/插件/静态工具。
2. **作用域**：ToolRegistry、权限、文件系统都是 Location-scoped；ApplicationTools 是 host 级共享。
3. **有界投影**：Model Tool Output 强制有界，超大溢出到临时 Managed File；durable 记录是有界预览，不是文件。
4. **权限横贯**：工具调用保留发起 turn 的 effective agent，agent 切换不改既有调用策略。
5. **Agent 是 dumb container**：build/plan/general 三个内置 agent，业务逻辑在边缘。

下一篇看工具背后的 Provider 与模型目录——OpenCode 如何汇聚 30+ provider 的模型成统一 Catalog。

---

**导航**：[← 06 · System Context](./06-System-Context.md) ｜ [08 · Provider 与模型 →](./08-Provider与模型.md)
