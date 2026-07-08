# 06 · System Context

> **写作定位（分）**：System Context 是 OpenCode 最具独创性的子系统。它把「系统提示」从一个大字符串拼装升级为一个可组合、可审计、可重放的代数。本篇拆解 Context Source / Context Epoch / Mid-Conversation System Message / Context Snapshot 四个核心概念，以及它们如何在 Safe Provider-Turn Boundary 协同。

## 一、为什么需要 System Context 代数

传统 AI 应用的「系统提示」是这样写的：把一堆字符串拼起来，塞进 `system` 字段。问题：

1. **不可审计**：日期变了、项目指令变了、Agent 切换了，都混在一次重写里，无法追溯。
2. **不可重放**：崩溃后想重放某个 turn，但那个 turn 的系统提示已经无法精确重建。
3. **缓存失效**：每次重写整个系统提示，prompt cache 命中率归零。
4. **动态困难**：「日期变了」「指令变了」如何精确地告诉模型，而不是粗暴重写？

OpenCode 的解法：把系统上下文建模成 **代数（algebra）**——一组可组合的 Context Source，通过 initialize / reconcile / replace 三个代数运算，在 Safe Boundary 按时序接纳变更。

### 概念配图

![System Context 代数：组合、快照、时序更新](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=An%20abstract%20algebra%20diagram%3A%20three%20colored%20blocks%20on%20the%20left%20representing%20context%20sources%20combine%20through%20a%20plus%20symbol%20into%20one%20opaque%20carrier%20block.%20An%20arrow%20points%20to%20a%20snapshot%20panel%20storing%20encoded%20JSON.%20A%20timeline%20below%20shows%20epoch%20boundaries%20with%20mid-conversation%20messages%20inserted%20at%20safe%20boundaries.%20Minimal%20blueprint%20aesthetic%2C%20teal%20and%20amber%20accents%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：左侧三个色块代表不同 Context Source，通过 `combine` 运算合成一个不透明载体。载体被编码成 JSON 存入 Context Snapshot。下方时间线上，Context Epoch 边界把基线系统上下文与 Mid-Conversation System Message 分开——基线在 Epoch 开始时渲染一次并缓存，后续变更在 Safe Boundary 作为时序指令插入，不重写基线。

## 二、核心概念

### 1. System Context

> 呈现给模型作为初始指令与按时序更新的结构化上下文集合。

它是一个 **不透明载体**，由零或多个 Context Source 组合而成。`SystemContext.combine(...)` 保留调用方顺序；System Context Registry 并发求值 producer 并按稳定 contribution-key 顺序组合，保证渲染确定性。

### 2. Context Source

> System Context 中一个独立观察的、有稳定 key 的类型化值。

一个 Context Source 包含：

- 稳定 key（命名空间化，重复 key 会让组合失败）
- JSON codec（比较与存储值）
- infallible loader（观察一次返回一个类型化值）
- 纯 baseline renderer（渲染初始文本）
- 纯 update renderer（渲染变更后的新状态文本）
- 可选 removal renderer（动态 source 移除时的文本）

`SystemContext.make(...)` 隐藏值的类型，让不同类型的 source 统一组合。它只组合 effectful producer 并渲染加载值——指令发现、source 身份、持久化、文件加载属于指令服务。

### 3. Context Epoch

> 一段期间，初始渲染的 System Context 作为不可变 provider-cache 基线。

一个 Epoch：

- 以一个不可变 **Baseline System Context** 开始。
- baseline durable 持久化，跨进程重启在 Epoch 内逐字复用。
- 在 compaction / Session 移动 / 不兼容上下文转换时 **结束**，开启新 Epoch。

### 4. Mid-Conversation System Message

> 通知模型某个 Context Source 新生效状态的 durable 时序指令。

当 Context Source 在 Epoch 内变化时，在 Safe Boundary 插入一条 Mid-Conversation System Message，包含该 source 的新生效状态。它：

- durable 持久化（即使后续 provider 尝试失败，重试时也原样回放）。
- 是 Session 消息历史的一部分（用户可见的 transcript 可隐藏它）。
- 下沉为 provider 原生时序指令角色（支持时）或包装的时序 fallback。

### 5. Context Snapshot

> 用于比较每个 Context Source 与上次进入 provider turn 的值的、可覆盖的 model-hidden JSON 状态。

Snapshot 与对应的 Mid-Conversation System Message **原子推进**。它存一个 codec 编码的 JSON 值，对可移除动态 source 还存预渲染的 removal 消息。

### 6. Safe Provider-Turn Boundary

> Provider 调用前、durable 输入提升与所需工具结算之后、可按时序接纳上下文变更的点。

在这个边界：新提升的用户输入或已结算的工具结果 **先于** 任何合并的 Mid-Conversation System Message。上下文变更 **懒采样**——source 变化不异步推送，只在下一个 Safe Boundary 加载比较。

## 三、代数运算

`core/src/system-context/index.ts` 提供三个核心运算：

```mermaid
flowchart LR
    SOURCES["Context Sources<br/>组合"] --> INIT["SystemContext.initialize"]
    INIT --> BASELINE["Baseline System Context<br/>+ 初始 Snapshot"]
    BASELINE --> EPOCH["Context Epoch 开始"]

    SOURCES --> RECON["SystemContext.reconcile<br/>（每 turn）"]
    RECON --> ACTION{next action}
    ACTION -->|"unchanged"| SAME["不变"]
    ACTION -->|"updated"| MID["一条 Mid-Conversation<br/>System Message"]
    ACTION -->|"replacement ready"| REPLACE["SystemContext.replace"]
    ACTION -->|"replacement blocked"| WAIT["等 unavailable 恢复"]

    REPLACE --> NEWBASE["新 Baseline + 新 Snapshot<br/>新 Epoch"]
```

> **图示说明**：三个代数运算。`initialize` 在 Epoch 开始时观察组合上下文一次，产生 Baseline + 初始 Snapshot。`reconcile` 每个 turn 在 Safe Boundary 观察组合上下文一次，返回四种 next action 之一：unchanged / updated（发一条 Mid-Conversation System Message）/ replacement ready（compaction 后重渲染）/ replacement blocked（之前接纳的上下文 unavailable）。`replace` 在 compaction 或其他 baseline 替换转换后渲染新生成。

### Unavailable Context（stale-while-revalidate）

Context Source loader 可能返回 **Unavailable Context**——预期性的暂时无法观察。

- 运行时保留先前生效状态，不发更新；或直到首次成功加载前省略它。
- 与「成功加载的缺失」不同：后者可能发 removal 文本。
- 普通 loader 直接返回值；有意 stale-while-revalidate 的 loader 显式返回 Unavailable Context。

## 四、Context Epoch 生命周期

```mermaid
sequenceDiagram
    participant R as SessionRunner
    participant SC as SystemContext
    participant SS as Context Snapshot
    participant H as Session History

    Note over R,H: 首个 Provider Turn（新 Epoch）
    R->>SC: initialize(composed)
    SC->>SC: 渲染完整 Baseline
    SC->>SS: 初始化 Snapshot（不发 Mid-Conversation）
    Note over R: 首次不发冗余的 Mid-Conversation

    loop 每个 turn 的 Safe Boundary
        R->>SC: reconcile(composed)
        alt unchanged
            SC-->>R: unchanged
        else updated
            SC->>SC: 渲染新状态文本
            SC->>H: 一条 Mid-Conversation System Message
            SC->>SS: 原子推进 Snapshot
        end
    end

    Note over R,H: Compaction 触发
    R->>SC: replace(composed)
    SC->>SC: 折叠当前完整上下文成新 Baseline
    SC->>SS: 新 Snapshot
    Note over H: 旧 Mid-Conversation 留 durable 审计<br/>但离开 projected model history
```

> **图示说明**：Context Epoch 生命周期。首个 turn 调 `initialize` 渲染 Baseline 并初始化 Snapshot，**不**发冗余的 Mid-Conversation。之后每个 turn 在 Safe Boundary 调 `reconcile`：unchanged 则不动；updated 则发一条 Mid-Conversation 并原子推进 Snapshot。compaction 触发 `replace`，折叠当前上下文成新 Baseline，旧 Mid-Conversation 留 durable 审计但离开 projected model history。

### 关键不变量

- 首次 provider turn 渲染最新完整 Baseline 并初始化 Snapshot，**不**发冗余 Mid-Conversation；初始上下文 unavailable 则阻塞该 turn（不持久化不完整 baseline）。
- 初始 System Context 准备 **先于** 首次 durable 输入提升——unavailable baseline 让输入保持 pending 可重试。
- compaction 开新 Epoch，重新渲染完整 Baseline + Snapshot；旧 Mid-Conversation 留 durable 审计但离开 model history。
- 模型/provider 切换 **保留** 当前 Epoch 与时序历史；新选择只影响下一个 provider turn。
- 移动 Session 清除其活动 Epoch，目的地必须先初始化完整 baseline 才能提升下一个 prompt。

## 五、System Context Registry

`core/src/system-context/` 还包含 **System Context Registry**——Location-scoped 的有序、有作用域 producer 注册表。

```mermaid
flowchart LR
    subgraph Registry["Location-scoped Registry"]
        BUILTIN["内置 Context Source<br/>（date / instructions / skills…）"]
        PLUGIN["插件定义 Context Source<br/>（热重载 follow-up）"]
    end

    REG["稳定 contribution-key 求值"] --> COMBINE["按稳定顺序 combine"]
    COMBINE --> CARRIER["System Context 载体"]

    BUILTIN --> REG
    PLUGIN --> REG
```

> **图示说明**：Registry 是 Location-scoped 的，收集内置与插件定义的 Context Source producer。它并发求值 producer 并按稳定 contribution-key 顺序组合，保证渲染确定性。插件定义的上下文注册与热重载生命周期是 follow-up，但建在同一 scoped registry 接缝上。

### 内置 Context Source

`CONTEXT.md` 列举的内置 source：

- **date**：日期 source，保留 host-local 日历日期行为（未来可配 user timezone）。
- **instructions**：首个指令服务 slice 观察全局与向上项目 `AGENTS.md` 文件，作为 **一个有序聚合** Context Source。变化时，其 Mid-Conversation 包含完整当前有序集并取代先前聚合值；无 ambient 指令时说明先前指令不再适用。
- **available-skill guidance**：所选 Agent 可用技能指引，在 Context Epoch 接纳前立即与 Location-wide registry source 组合。只列出该 Agent 允许的 name + description；skill body 与 location 只通过权限检查的 `skill` 工具暴露。Agent 切换若改变该指引，发一条 Mid-Conversation 同时 **保留** 当前 baseline。

## 六、与 Session 引擎的协同

System Context 与 Session 引擎在 Safe Provider-Turn Boundary 协同：

| 事件 | Session 引擎动作 | System Context 动作 |
|------|------------------|---------------------|
| 首个 turn | 加载 history | `initialize` 渲染 Baseline + Snapshot |
| Safe Boundary | 提升输入 / 结算工具 | `reconcile`，必要时发 Mid-Conversation |
| compaction | 触发 | `replace` 开新 Epoch |
| Agent/模型切换 | 影响下个 turn | 保留 Epoch，可能发 skill guidance Mid-Conversation |
| Session 移动 | 清除活动 Epoch | 目的地重新 `initialize` |
| 上下文 source 变化 | 不唤醒 idle session | 下个 Safe Boundary 懒加载比较 |

关键约束（`CONTEXT.md`）：「Context source changes never wake idle sessions; the next naturally scheduled Safe Provider-Turn Boundary loads and compares current values lazily」。

## 七、使用案例

### 案例 1：日期变化

用户在 23:59 发了条消息，模型响应跨过零点。

- 当前 Epoch 的 Baseline 已含「今天是 7 月 8 日」。
- 零点后下一个 Safe Boundary，`reconcile` 发现 date source 变了。
- 发一条 Mid-Conversation System Message：「当前日期：7 月 9 日」（**只**说新生效状态，不说旧日期——这是 `CONTEXT.md` 示例对话明确的设计）。
- Snapshot 原子推进。

### 案例 2：项目指令变化

用户编辑了 `AGENTS.md`。

- 下一个 Safe Boundary，instructions source 的聚合值变了。
- 发一条 Mid-Conversation，包含 **完整当前有序集** 并取代先前聚合值。
- 模型在时序中看到新指令生效。

### 案例 3：compaction

对话变长触发 compaction。

- `replace` 折叠当前完整 System Context 成新 Baseline。
- 旧 Mid-Conversation 留 durable 审计但离开 model history。
- 新 Epoch 的 Baseline 作为新的 provider-cache 前缀，缓存重新生效。

## 八、本篇小结（分）

System Context 代数把「系统提示」从脆弱的字符串拼装升级为：

- **可组合**：Context Source 通过 `combine` 按稳定顺序组合，确定性渲染。
- **可审计**：每次变更都是一条 durable Mid-Conversation System Message。
- **可重放**：Baseline + Snapshot + 时序消息可精确重建任意 turn 的上下文。
- **缓存友好**：Epoch 内 Baseline 不可变，prompt cache 命中率高。
- **动态精确**：「日期变了」「指令变了」「Agent 切了」都能精确、最小化地传达。

它与 Session 引擎的契约是「Safe Boundary 懒采样、不唤醒 idle session」。这套代数是 OpenCode 区别于普通 AI 聊天客户端的核心创新之一。

下一篇看 OpenCode 如何把「工具调用」也做成一套类型化、可权限控制、可结算投影的系统。

---

**导航**：[← 05 · 网络契约层](./05-网络契约层.md) ｜ [07 · 工具与 Agent →](./07-工具与Agent.md)
