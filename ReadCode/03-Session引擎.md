# 03 · Session 引擎

> **写作定位（分）**：Session 引擎是 OpenCode 的心脏。本篇深入 V2 Session Core 的实现：录入与执行分离、Provider Turn 循环、工具结算、续跑与中断、compaction。这是全项目概念最密集的部分，也是 `CONTEXT.md` 与 `specs/v2/session.md` 反复雕琢的核心约束所在。

## 一、Session 引擎要解决什么

一个 AI 编码代理的会话引擎要同时满足：

1. **持久**：进程崩溃不丢已提交的输入与历史。
2. **可中断**：用户随时打断正在跑的模型调用。
3. **可恢复**：重启后能从 durable 状态继续。
4. **可重试**：模型调用失败能精确重试。
5. **可并发控制**：同一 Session 不能并发跑两个 turn；不同 Session 可以并行。
6. **上下文一致**：续跑时上下文与首次一致，不因内存状态漂移。

OpenCode 的解法是：**把会话建模成 durable 数据 + 进程内 drain 调度 + 单次 Provider Turn 循环**。

### 概念配图

![Session 引擎：durable 数据层与进程内 drain 调度](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=A%20technical%20illustration%20of%20a%20session%20engine%3A%20left%20side%20shows%20a%20durable%20storage%20column%20with%20session_input%20rows%20stacked%2C%20right%20side%20shows%20a%20process-local%20drain%20loop%20with%20arrows%20cycling%20through%20promote%2C%20provider%20turn%2C%20tool%20settle%2C%20continue.%20A%20dashed%20line%20connects%20admit%20to%20wake.%20Clean%20blueprint%20style%2C%20blue%20and%20white%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：左侧是 durable 数据层（`session_input` 收件箱、Session History、Provider Turn 记录）；右侧是进程内 drain 循环。`admit` 把输入写入 durable 收件箱，`wake` 建议性地触发 drain。drain 在安全边界把输入 promote 成历史消息，跑一次 Provider Turn，结算工具，判断是否续跑。整个循环不持有跨 turn 的内存状态——每个 turn 都从 durable history 重新加载。

## 二、核心约束（来自 AGENTS.md）

阅读 Session 引擎源码前，必须先记住 `AGENTS.md` 里「V2 Session Core」一节的约束。这些约束不是建议，而是被代码与测试强制执行的不变量：

1. **录入与执行分离**：`SessionV2.prompt(...)` 录入一条 durable `session_input` 行，再调度 advisory `SessionExecution.wake(sessionID)`，除非 `resume: false` 请求只录入。
2. **ID 复用语义**：复用 Session ID = 接管已有 Session；复用 prompt message ID = 仅当 Session/prompt/delivery 三者全匹配时精确重试，否则失败。
3. **SessionExecution 进程全局**：按 Session ID 路由，本地实现拥有进程内协调器，仅在 drain 开始时通过 `SessionStore` + `LocationServiceMap.get(session.location)` 发现放置位置；**任何层都不应接收 Session ID**（避免泄漏抽象）。
4. **每轮一次 `llm.stream`**：每个 provider turn 恰好一次 `llm.stream(request)`，续跑前重载 projected history；**禁止桥接 legacy `SessionPrompt.loop(...)` 或把编排委派给内存 tool loop**。
5. **本地 drain 进程内**：直到 clustering 实现。`SessionRunCoordinator` 合并同 Session 的 resume、合并 prompt 唤醒、允许不同 Session 并发。
6. **delivery 词汇显式**：steer 默认在当前 drain 仍需续跑时于下一个安全边界提升；queue 输入在 Session 即将空闲时才提升一个，再重新评估续跑。

## 三、Session 引擎组件关系

```mermaid
flowchart TB
    USER["用户 / Client"]
    SESSV2["SessionV2 服务门面<br/>session.ts"]
    INPUT["SessionInput.admit<br/>录入 durable session_input"]
    EXEC["SessionExecution<br/>execution.ts 接口"]
    EXECLOCAL["SessionExecutionLocal<br/>execution/local.ts 进程内路由"]
    COORD["SessionRunCoordinator<br/>合并 resume / 唤醒 / 并发"]
    STORE["SessionStore"]
    LOCMAP["LocationServiceMap<br/>.get(session.location)"]
    RUNNER["SessionRunner<br/>runner/llm.ts"]
    LLM["llm.stream<br/>每轮一次"]
    TOOLS["ToolRegistry.settle<br/>工具结算"]
    HISTORY["Session History<br/>projected"]
    DB[("SQLite<br/>durable")]

    USER --> SESSV2
    SESSV2 --> INPUT
    INPUT --> DB
    SESSV2 -->|"resume!=false"| EXEC
    EXEC --> EXECLOCAL
    EXECLOCAL --> COORD
    COORD --> STORE
    COORD --> LOCMAP
    LOCMAP --> RUNNER
    RUNNER --> HISTORY
    HISTORY --> DB
    RUNNER --> LLM
    LLM --> TOOLS
    TOOLS --> HISTORY
    RUNNER -->|"续跑?"| RUNNER
```

> **图示说明**：Session 引擎分两条路径。**录入路径**（左）：`SessionV2.prompt` → `SessionInput.admit` 写 durable `session_input`。**执行路径**（右）：`SessionV2.prompt`（`resume != false`）→ `SessionExecution.wake` → `SessionExecutionLocal` → `SessionRunCoordinator` 协调 → 通过 `LocationServiceMap` 找到该 Session 所在 Location 的 `SessionRunner` → Runner 循环（加载 history → 一次 `llm.stream` → 工具结算 → 判断续跑）。虚线表示 advisory 唤醒，不保证立即执行。

## 四、SessionV2 服务门面（`session.ts`，486 行）

`session.ts` 是 Session 引擎对外的 Effect 服务门面，提供一组 dumb container 风格的 API：

| 方法 | 作用 |
|------|------|
| `list(...)` | 分页列出 Session（Page + 不透明游标） |
| `create(...)` | 创建 Session；省略 ID 则生成，复用 ID 则接管已有 |
| `get(...)` | 取单个 Session，未知则 `SessionNotFoundError` |
| `messages(...)` | 分页取 projected 消息（Page + 游标） |
| `message(...)` | 取单条消息（资源查找，未知 owner 失败 `MessageNotFoundError`） |
| `events(...)` | durable 事件流，可从 `after` 序列回放 |
| `history(...)` | 取 projected 会话历史 |
| `prompt(...)` | 录入输入 + 可选 `resume` 调度执行 |
| `interrupt(...)` | 中断本进程活动执行（幂等，idle/未持有为 no-op） |
| `revert(...)` | 回退到某条消息 |
| `switchAgent(...)` / `switchModel(...)` | 切换后续 Agent / 模型 |
| `active()` | 快照本进程前台 drain 注册表 |

关键点：`prompt` 是录入与执行的 **分界点**。它先 `admit` 一条 durable 输入，再根据 `resume` 决定是否 `wake`。`CONTEXT.md` 明确：「public 操作仍是 `sessions.prompt(...)`；`SessionInput.admit` 是内部原语，而公共 `Admission` 结果与 `resume` 选项表达其 durable 录入语义」。

## 五、Provider Turn 循环（`runner/llm.ts`，432 行）

`SessionRunner` 是执行路径的核心。一个 drain 内部是一个 Provider Turn 循环：

```mermaid
flowchart TB
    START([Drain 开始]) --> LOAD[加载 projected history]
    LOAD --> BOUNDARY[Safe Provider-Turn Boundary]
    BOUNDARY --> PROMOTE{有合格输入?}
    PROMOTE -->|是| ADMIT[提升一条输入为用户消息]
    PROMOTE -->|否| CTX[采样 Agent / 模型]
    ADMIT --> CTX
    CTX --> RECON[reconcile System Context]
    RECON --> STREAM[一次 llm.stream request]
    STREAM --> PROJECT[投影响应到 history]
    PROJECT --> TOOLS{有工具调用?}
    TOOLS -->|是| SETTLE[ToolRegistry.settle 结算]
    SETTLE --> PROJECT
    TOOLS -->|否| CONT{需要续跑?}
    PROJECT --> CONT
    CONT -->|是| LOAD
    CONT -->|否| IDLE([Session 空闲])
```

> **图示说明**：SessionRunner 的单 drain 循环。每个 Provider Turn 在「Safe Boundary」开始：先提升合格输入、采样 Agent/模型、reconcile System Context，然后 **恰好一次** `llm.stream`。响应投影到 history 后，若有工具调用则结算（工具结果也投影为有界的 Model Tool Output），再判断是否续跑。续跑时 **重新加载 projected history**，绝不复用内存里的对话状态——这是 V2 与 legacy `SessionPrompt.loop` 的根本区别。

### 为什么禁止内存 tool loop？

`AGENTS.md` 明确：「Do not bridge through legacy `SessionPrompt.loop(...)` or delegate orchestration to an in-memory tool loop」。原因：

- 内存 loop 会累积未持久化的状态，崩溃后无法精确恢复。
- 内存 loop 绕过了 System Context 的 Safe Boundary reconcile，上下文会漂移。
- 内存 loop 让「一次 provider turn 一次 `llm.stream`」的不变量无法保证。

V2 的做法是：每个工具调用结果都先 durable 化（投影为 Model Tool Output），续跑时从 durable history 重新加载。这样即使第 5 个工具调用后崩溃，重启后也能从第 4 个工具结果之后精确续跑。

## 六、SessionRunCoordinator（协调器）

`SessionRunCoordinator` 是进程内本地协调器，解决三个并发问题：

| 场景 | 行为 |
|------|------|
| **同 Session 显式 resume 合并** | 同一 Session 的多次 `resume` 调用合并成一次 drain |
| **prompt 唤醒合并** | 多次 `wake` 在一个 drain 内合并，避免重复 drain |
| **不同 Session 并发** | 不同 Session 的 drain 可并行运行 |

它还负责「advisory wake 只排空合格 durable inbox 行」的语义——`CONTEXT.md` 明确：「Advisory wakes drain eligible durable inbox rows only; post-crash continuation recovery requires a separate explicit design before it may retry provider work」。

换言之：**advisory wake 不会自动重试崩溃前的 provider 工作**。崩溃恢复是单独的设计，需要显式实现。

## 七、中断（Interrupt）

`sessions.interrupt({ sessionID })` 的语义（来自 `CONTEXT.md`）：

1. 先验证 durable Session 存在，否则 `SessionNotFoundError`。
2. 对已知 Session，**中断是幂等的**：idle / 已结算 / 本地未持有的执行都是 no-op。
3. V2 中断 **针对该 Session 当前的进程内所有权链**。

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as SessionV2
    participant E as SessionExecution
    participant R as SessionRunner
    participant L as llm.stream

    U->>S: interrupt(sessionID)
    S->>E: interrupt(sessionID)
    alt Session 在本进程活动
        E->>R: 中断所有权链
        R->>L: 取消当前 fiber
        L-->>R: Canceled
        R->>S: 清理 coalesced wake
        S-->>U: ok
    else idle 或未持有
        E-->>S: no-op
        S-->>U: ok
    end
```

> **图示说明**：中断流程。中断先到 `SessionExecution`，若该 Session 在本进程活动，则中断其所有权链（取消当前 `llm.stream` 的 fiber），清理合并的唤醒。若 idle 或本地未持有，直接 no-op 返回成功——这是幂等性的体现。

## 八、Compaction 与 Context Epoch

当对话变长，token 压力增大，OpenCode 会触发 **compaction**。compaction 的语义（`CONTEXT.md`）：

- compaction **开启一个新的 Context Epoch**：重新渲染一份完整的 Baseline System Context + 新的 Context Snapshot。
- 之前的 Mid-Conversation System Messages 仍是 durable 审计历史，但 **离开 projected model history**（不再喂给模型）。
- 下一个 provider turn 用新的 baseline。

`specs/v2/schema-changelog.md` 记录了 2026-06-05 引入的「执行自动 compaction」。compaction 的触发与上下文代数的关系详见 [06 · System Context](./06-System-Context.md)。

## 九、Delivery 词汇：steer 与 queue

`CONTEXT.md` 把 prompt 的 delivery 模式显式化：

| 模式 | 行为 |
|------|------|
| **steer（默认）** | 在当前 drain 仍需续跑时，于下一个 Safe Boundary 提升。提升任意新用户输入会重置所选 Agent 的 provider-turn 额度；一批 steer 一起提升只重置一次。 |
| **queue** | 在当前 drain 仍需续跑时 **不提升**。当 Session 即将空闲时，提升一个 queued 输入，再重新评估续跑，再决定是否提升下一个。 |

这套显式词汇让「插话」与「排队」有了精确语义，避免模型在错误时机看到新输入。

## 十、Model Tool Output 的有界投影

工具结果不能无限大塞进 history。`CONTEXT.md` 定义了 **Model Tool Output**：

- 工具执行后，`ToolRegistry.settle(...)` 把结果投影为 **有界的** Model Tool Output，持久化到 Session history。
- 工具可以语义化地塑形这个投影，但 Tool Registry 强制最终大小限制（按配置的最大行数或 UTF-8 字节，先到先限）。
- 超大文本输出：history 里保留有界预览，完整文本移到 **Managed Tool Output File**（共享工具输出目录下的临时文件）。
- Managed 文件是临时的，可能过期；**有界的 Model Tool Output 才是 durable 可回放的记录**，文件不是。
- 截断的输出在预览与 typed managed 路径里都标识其完整文本位置。

这保证 history 永远有界，模型回放稳定，同时不丢失完整输出（操作者可查）。

## 十一、本篇小结（分）

Session 引擎是 OpenCode 的心脏，它的复杂度来自一个根本张力：**模型执行是非确定性的、易失败的、需要上下文的；而会话必须是持久的、可恢复的、上下文一致的**。

OpenCode 的解法是把这两端彻底分离：

- **durable 端**：`session_input` 收件箱、Session History、Context Snapshot、Provider Turn 记录——全部持久化，可重放。
- **执行端**：进程内 drain 循环，每个 turn 从 durable 状态重新加载，恰好一次 `llm.stream`，不持有跨 turn 内存状态。

中间用 `SessionExecution`（进程全局、按 Session ID 路由）+ `SessionRunCoordinator`（合并/并发）+ `SessionRunner`（单 turn 循环）三层把它们连起来。这套设计让「单机正确性」清晰，又为未来 clustering 预留了 `LocationServiceMap` 接缝。

下一篇我们离开 Session 引擎，去看它每次 turn 调用的 `llm.stream` 背后——`@opencode-ai/llm` 包的 Schema-first 设计。

---

**导航**：[← 02 · Core 核心层](./02-Core核心层.md) ｜ [04 · LLM 抽象层 →](./04-LLM抽象层.md)
