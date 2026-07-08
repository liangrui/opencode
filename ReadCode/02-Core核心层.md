# 02 · Core 核心层

> **写作定位（分）**：`@opencode-ai/core` 是整个项目的领域心脏。本篇拆解它的目录结构、关键模块、领域服务形态与 Effect Layer 组织方式。Session 引擎与 System Context 因其复杂度单独成篇（03、06），本篇聚焦 Core 的「骨架」。

## 一、Core 的定位

Core 包含 OpenCode 运行时所需的全部领域逻辑：Session 管理、工具、Agent、Provider、Catalog、Config、权限、文件系统、PTY、事件、插件 hook 契约、System Context。它是 **private** 包，不直接发布，由 `opencode` 主宿主或 `sdk-next` 组合后对外暴露。

依赖方向上，Core 依赖 `@opencode-ai/schema`（类型）、`@opencode-ai/llm`（LLM 抽象）、`@opencode-ai/plugin`（插件契约）、`@opencode-ai/effect-drizzle-sqlite`（存储），并集成了 30+ 个 AI SDK provider 适配。

### 概念配图

![Core 包内部模块关系](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=A%20hub-and-spoke%20diagram%20showing%20a%20central%20core%20module%20with%20spokes%20to%20surrounding%20domain%20modules%3A%20session%2C%20tool%2C%20agent%2C%20provider%2C%20catalog%2C%20config%2C%20permission%2C%20filesystem%2C%20pty%2C%20event.%20Each%20module%20is%20a%20rounded%20square.%20The%20central%20hub%20glows%20softly.%20Flat%20isometric%20style%2C%20blue-purple%20gradient%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：Core 内部是一个「中心辐射」结构。Session 引擎是中枢，向外辐射到工具、Agent、Provider、Config、权限、文件系统、PTY、事件等模块。每个模块都是一个 typed 的 Effect Service，通过 Context.Service + layer 模式组合。

## 二、目录结构

```
packages/core/src/
├── session.ts                  # Session V2 服务门面（list/create/prompt/interrupt…）
├── session/                    # Session 引擎内部
│   ├── runner/                 #   SessionRunner（每轮 llm.stream + 工具结算）
│   ├── execution/              #   SessionExecution（进程内本地路由）
│   └── ...
├── system-context/             # System Context 代数（见 06 篇）
├── tool/                       # 工具系统（registry + 内置工具）
├── agent.ts                    # AgentV2 服务
├── provider.ts                 # Provider re-export
├── catalog.ts                  # 模型 Catalog
├── config.ts                   # Config 服务
├── permission.ts               # 权限服务
├── policy.ts                   # 策略服务
├── location.ts                 # Location（工作区/放置点）
├── location-services.ts        # Location 服务映射
├── filesystem.ts               # 文件系统抽象
├── pty.ts                      # PTY 抽象
├── event.ts                    # 事件服务
├── plugin.ts                   # 插件 hook 契约
├── skill.ts                    # Skill 服务
├── project.ts                  # 项目服务
├── repository.ts               # 仓库服务
├── git.ts                      # Git 操作
├── credential.ts               # 凭证服务
├── account.ts                  # 账户服务
├── npm.ts                      # npm 集成
├── image.ts                    # 图像处理
├── snapshot.ts                 # 快照
├── state.ts                    # 状态容器
├── observability.ts            # 可观测性
├── ripgrep.ts                  # ripgrep 集成
├── effect/                     # Effect Layer 组合（layer-node、app-node）
├── database/                   # SQLite（bun/node 条件实现）
├── pty/                        # PTY（bun/node 条件实现）
├── filesystem/                 # 文件系统（bun/node 条件实现）
├── plugin/provider/            # 30+ Provider 适配
└── config/                     # Config 子模块
```

## 三、领域服务形态

Core 里的每个领域服务都遵循一套统一的 Effect 服务形态（见 `specs/v2/instructions.md`）。以 `AgentV2` 为例，其代码组织如下：

```mermaid
flowchart TB
    subgraph Schema["Schema 层"]
        ID["Agent.ID<br/>branded string"]
        INFO["Agent.Info<br/>Schema.Struct"]
    end
    subgraph Errors["Typed Errors"]
        NOTFOUND["AgentNotFound"]
    end
    subgraph Service["Service 层"]
        IFACE["Interface<br/>get/all/available/default/select"]
        CTX["Context.Service<br/>tag"]
        LAYER["layer + defaultLayer"]
    end
    subgraph State["State 层"]
        STATE["状态容器<br/>Effect Ref / Subject"]
    end
    subgraph Export["导出"]
        SELF["export * as AgentV2<br/>from './agent'"]
    end

    Schema --> Service
    Errors --> Service
    Service --> State
    Service --> Export
```

> **图示说明**：Core 服务形态五件套——Schema（branded ID + Info 结构）→ Typed Errors → Service（Interface + Context.Service tag + layer）→ State 容器 → 自导出。这种高度一致的形态让每个服务读起来都「长一个样」，降低了认知负担。参考 `AGENTS.md` 的「In `src/config`, follow the existing self-export pattern」。

### AgentV2 服务示例（`agent.ts`，111 行）

`agent.ts` 是这种「dumb container」服务形态的典型。它提供：

- `get(id)` / `all()` / `available()` / `default()` / `select(...)` / `activate(...)` 等 dumb container API
- 状态容器持有当前激活的 agent 与可用列表
- 不包含业务逻辑，业务逻辑在插件与 Session Runner 里

`specs/v2/instructions.md` 把这种形态描述为「把行为从大应用服务迁出到插件；Core 服务成小型 typed 容器」。这意味着 Core 越来越像一个「类型化的状态与服务容器」，真正的行为（如具体的 tool 实现、provider 适配）放在边缘。

## 四、关键模块速览

### 1. Location（放置点）

`location.ts` 定义了 **Location**——一个工作区/放置点标识。所有 Location-scoped 服务（SessionRunner、工具注册表、权限、文件系统）都绑定到 Location。

- 省略 `Location.workspaceID` 表示 **implicit-local**（隐式本地）放置。
- 显式 workspace identity 留给未来 clustering 语义。

`location-service-map.ts` 提供 `LocationServiceMap.get(session.location)`，在 drain 开始时发现该 Session 应该跑在哪个 Location 的服务上。

### 2. 工具系统（`tool/`）

| 文件 | 行数 | 作用 |
|------|------|------|
| `registry.ts` | 147 | ToolRegistry：materialize 定义、settle 调用、权限过滤 |
| `bash.ts` | 207 | Shell 命令执行（超时、输出截断、外部目录告警） |
| `edit.ts` | 223 | 精确编辑（oldString/newString 替换 + diff 输出） |
| `read.ts` | 117 | 文件/目录读取（分页、图像） |
| `write.ts` | 101 | 文件写入 |
| `read-filesystem.ts` | — | 文件系统作用域的读取 |
| `glob.ts` / `webfetch.ts` / `websearch.ts` / `todowrite.ts` / `question.ts` | — | 其他内置工具 |
| `application-tools.ts` | — | 宿主级应用工具服务（host 的 Locations 共享） |
| `builtins.ts` | — | 内置工具集合 |

工具系统的设计细节见 [07 · 工具与 Agent](./07-工具与Agent.md)。

### 3. Provider 与 Catalog

- `provider.ts`（25 行）：从 schema re-export Provider 相关类型（ID/AISDK/Native/Api/Request/Info）。
- `catalog.ts`：模型 Catalog，负责从 config、models.dev、auth、插件等来源汇聚可用模型。
- `plugin/provider/`：30+ provider 适配（anthropic、openai、google、bedrock、azure、xai、groq、mistral、cohere、perplexity、cerebras、deepinfra、togetherai、vercel、alibaba、openrouter、github-copilot、gitlab、cloudflare、snowflake、sap、venice、nvidia 等）。

详见 [08 · Provider 与模型](./08-Provider与模型.md)。

### 4. Config（`config.ts`，227 行）

Config 服务负责加载 `opencode.json` / `opencode.jsonc`（不支持 legacy `config.json`），合并多级优先级（全局配置目录、祖先项目目录、`.opencode` 目录），并加载 policy。Config 子模块采用自导出模式：

```ts
// src/config/index.ts 风格
export * as ConfigAgent from "./agent"
export * as ConfigModel from "./model"
// ...
```

详见 [10 · Plugin 配置存储](./10-Plugin配置存储.md)。

### 5. 事件（`event.ts`）

Core 维护两套事件：

- **durable events**：持久化到数据库的 Session 事件流，可通过 `sessions.events({ sessionID, after })` 回放。
- **live-only events**：进程内实时事件，通过 `events.subscribe()` 订阅，无回放保证。

`event-manifest.ts`（在 opencode 包）定义公共事件 manifest。

## 五、Effect Layer 组织

Core 的服务通过 Effect 的 Layer 机制组合。两个关键入口：

- `effect/layer-node.ts`：Node 环境的基础 Layer 组合（数据库、文件系统、PTY 等 node 实现）。
- `effect/app-node.ts`：完整应用 Layer（在 layer-node 基础上叠加所有领域服务）。

Server 的 `routes.ts` 用 `LayerNode.group` 聚合进程级服务：

```ts
// server/src/routes.ts 中的 applicationServices（示意）
const applicationServices = LayerNode.group({
  Database,
  EventV2,
  httpClient,
  ToolOutputStoreCleanupNode,
  SessionV2,
  PermissionSaved,
  PtyTicket,
  Credential,
  PtyEnvironment,
  LocationServiceMap,
})
```

这套 Layer 组合是「依赖注入」式的：上层（Server / sdk-next）声明需要哪些服务，Effect 编译期保证所有依赖都被提供。

## 六、条件实现：Bun vs Node

Core 用 `imports` 字段为三个有平台差异的子系统提供条件实现：

```mermaid
flowchart LR
    CALLER["上层代码<br/>import '#sqlite'"]
    subgraph Bun["Bun 运行时"]
      SQLITE_BUN["sqlite.bun.ts<br/>bun:sqlite"]
      PTY_BUN["pty.bun.ts<br/>bun-pty"]
      FFF_BUN["fff.bun.ts<br/>@ff-labs/fff-bun"]
    end
    subgraph Node["Node 运行时"]
      SQLITE_NODE["sqlite.node.ts<br/>better-sqlite3 适配"]
      PTY_NODE["pty.node.ts<br/>@lydell/node-pty"]
      FFF_NODE["fff.node.ts<br/>node 适配"]
    end
    CALLER --> Bun
    CALLER --> Node
```

> **图示说明**：上层代码用 `#sqlite`、`#pty`、`#fff` 这种裸标识符导入，Bun/Node 运行时各自解析到对应实现。这让 Core 的领域代码与平台实现彻底解耦——同一份 `session.ts` 在两个运行时下行为一致，只是底层存储/PTY/文件系统 watcher 不同。

## 七、本篇小结（分）

Core 是 OpenCode 的领域心脏，但它刻意保持「dumb container」形态：每个服务都是类型化的状态与服务容器，行为下沉到插件与边缘适配。这种设计让 Core 稳定、可测试、可组合，而把易变的部分（具体工具、provider 怪癖、UI 行为）推到外层。

Core 里最复杂、最核心的子系统是 **Session 引擎**——下一篇专门拆解它如何把「录入、提升、Provider Turn、工具结算、续跑」编排成一个可中断可恢复的 durable 循环。

---

**导航**：[← 01 · 整体架构](./01-整体架构.md) ｜ [03 · Session 引擎 →](./03-Session引擎.md)
