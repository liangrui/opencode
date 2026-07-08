# 10 · Plugin 配置存储

> **写作定位（分）**：本篇覆盖 OpenCode 的扩展与基础设施：插件系统、配置加载、SQLite 存储集成、codemode 受限代码执行、http-recorder 录制回放。这些是把核心能力「落地并扩展」的支撑层。

## 一、插件系统

`@opencode-ai/plugin` 是插件 SDK，导出多个子路径：

```jsonc
"exports": {
  "./tool":   "./src/tool.ts",
  "./tui":    "./src/tui.ts",
  "./shell":  "./src/shell.ts",
  "./v2/effect/*": "./src/v2/effect/*.ts",
  "./v2/promise":  "./src/v2/promise.ts",
  ".":       "./src/index.ts"
}
```

### 概念配图

![插件系统多入口扩展](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=A%20central%20plugin%20SDK%20hub%20with%20four%20spokes%20going%20out%20to%20tool%2C%20tui%2C%20shell%2C%20and%20v2%20adapters.%20Each%20spoke%20ends%20in%20a%20small%20module%20card.%20The%20hub%20sits%20on%20top%20of%20a%20core%20foundation%20layer.%20Minimal%20flat%20technical%20illustration%2C%20violet%20and%20gray%20palette%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：插件 SDK 是中心枢纽，向四个方向辐射：tool（自定义工具）、tui（TUI 槽位）、shell（shell 集成）、v2（Effect / Promise 适配）。插件建立在 Core 基础层之上，但不修改核心——通过注册而非 fork 扩展。

### 插件能扩展什么

| 扩展点 | 子路径 | 说明 |
|--------|--------|------|
| 自定义工具 | `./tool` | 注册 `Tool.make` 风格的工具 |
| TUI 槽位 | `./tui` | 注册 TUI 组件槽位（sidebar / home / system） |
| Shell 集成 | `./shell` | shell 相关扩展 |
| Provider | Core 内 `plugin/provider/` | 30+ 内置 provider 适配 |
| Context Source | `core/src/system-context/` Registry | 插件定义的上下文源（热重载 follow-up） |

### 插件生命周期

`specs/v2/catalog-config-plugin-lifecycle.md` 讨论插件激活/禁用对 Catalog 状态变更可见性的影响。当前选 option B（replayable Location-scoped Catalog transforms），插件激活/禁用通过可重放的 transform 反映到 Catalog。

### TUI 插件运行时

TUI 侧的 `packages/tui/src/plugin/` 提供 `createPluginRuntime`、`PluginRuntimeProvider`、`TuiPluginHost`、`createTuiApi`、`createTuiApiAdapters`。`feature-plugins/` 是内置功能插件槽位实现（system / home / sidebar）。

### 示例插件文件

仓库根的 `.opencode/` 是 OpenCode 自举配置，包含示例：

- `.opencode/plugin/tui-smoke.tsx` — TUI 插件示例
- `.opencode/tool/github-pr-search.ts` / `github-triage.ts` — 自定义工具示例
- `.opencode/agent/duplicate-pr.md` / `triage.md` — 自定义 Agent 示例
- `.opencode/command/` — 自定义命令（ai-deps、changelog、commit、issues、learn、rmslop、spellcheck、translate）

这些本身就是阅读插件 API 的最佳范例。

## 二、配置系统

`config.ts`（227 行）是 Config 服务，负责加载与合并配置。

### 配置文件发现

`specs/v2/config.md` 描述 V2 用单一 config schema，发现 `opencode.json` / `opencode.jsonc`（**不支持** legacy `config.json`），位置：

```mermaid
flowchart TB
    GLOBAL["全局配置目录<br/>(xdg config)"]
    ANCESTOR["祖先项目目录<br/>(向上查找)"]
    DOTOP[".opencode/ 目录"]

    MERGE["多级优先级合并"]
    POLICY["policy 加载"]

    GLOBAL --> MERGE
    ANCESTOR --> MERGE
    DOTOP --> MERGE
    MERGE --> POLICY
    POLICY --> CONFIG["最终 Config"]
```

> **图示说明**：Config 从三个位置发现 `opencode.json/jsonc`：全局配置目录、祖先项目目录（向上查找）、`.opencode/` 目录。多级优先级合并后，加载 policy。`OPENCODE_DISABLE_PROJECT_CONFIG` 环境变量可禁用项目配置（全局指令仍生效）。

### 自导出模式

`src/config/` 子模块遵循自导出模式（`AGENTS.md`）：

```ts
// src/config/index.ts 风格
export * as ConfigAgent from "./agent"
export * as ConfigModel from "./model"
// ...
```

新增 config 模块时在顶部加一行 `export * as ConfigXxx from "./xxx"` 即可。

### Config Review

`specs/v2/config.md` 是 V2 Config Review，把 legacy 配置 schema 拆成小组逐项审查（pending / keep / remove / redesign）。V2 用单一 config schema，逐步清理 legacy 选项。

## 三、存储集成

OpenCode 用 SQLite（Drizzle ORM）做 durable 存储。三个相关包：

### `@opencode-ai/effect-drizzle-sqlite`

Effect + Drizzle + SQLite 集成。包含：

- `effect-sqlite` — Effect SQLite 抽象
- `migrator` — 迁移工具
- `sqlite-core/effect` — Drizzle sqlite-core 的 Effect 适配

`drizzle.config.ts` 配置迁移，`script/migration.ts` 生成迁移，`data-migration.sql.ts` 是数据迁移脚本。

### `@opencode-ai/effect-sqlite-node`

Effect SQLite 的 Node 适配。

### 条件实现

Core 通过 `#sqlite` imports 提供 Bun / Node 条件实现：

```mermaid
flowchart LR
    CODE["Core 领域代码<br/>import '#sqlite'"]
    subgraph Bun["Bun"]
        BUN["sqlite.bun.ts<br/>bun:sqlite"]
    end
    subgraph Node["Node"]
        NODE["sqlite.node.ts<br/>better-sqlite3 风格"]
    end
    CODE --> Bun
    CODE --> Node
```

> **图示说明**：Core 用 `#sqlite` 裸标识符导入，Bun 解析到 `bun:sqlite`，Node 解析到 node 适配。领域代码与平台实现解耦。

### Schema 定义规范

`AGENTS.md` 强制 Drizzle schema 用 snake_case 字段名，避免重定义列名字符串：

```ts
// Good
const table = sqliteTable("session", {
  id: text().primaryKey(),
  project_id: text().notNull(),
  created_at: integer().notNull(),
})

// Bad
const table = sqliteTable("session", {
  id: text("id").primaryKey(),
  projectID: text("project_id").notNull(),
  createdAt: integer("created_at").notNull(),
})
```

### 存储演进

`specs/storage/` 有两个存储演进规格：

- `effect-sqlite-package.md` — effect-sqlite 包设计
- `remove-opencode-db.md` — 移除 opencode db 的计划

## 四、codemode：受限代码执行

`@opencode-ai/codemode` 描述为「Effect-native confined code execution over schema-described tools」。基于 acorn / typescript 的受限代码执行与 schema 描述工具。

```
packages/codemode/src/
├── codemode.ts          # 核心
├── tool.ts              # 工具
├── tool-runtime.ts      # 工具运行时
├── tool-schema.ts       # 工具 schema
├── tool-error.ts        # 工具错误
├── values.ts            # 值
└── index.ts
```

`codemode.md` 是其文档。它让模型生成的代码在 **受限沙箱** 里执行，通过 schema 描述可用工具，而非任意执行。test/ 下有 codemode / enumeration / openapi / parity / promise / signature / stdlib 等测试。

## 五、http-recorder：录制回放

`@opencode-ai/http-recorder` 描述为「Record and replay Effect HTTP client traffic with deterministic cassettes」。VCR 风格的 HTTP 流量录制/回放，公开 `publishConfig: public`，是少数发布到 npm 的包。

用途：在测试里录制真实 provider HTTP 流量成 cassette，回放时确定性复现，避免测试依赖网络与配额。`packages/llm/test/` 下大量 `recorded-*.ts` 文件（`recorded-golden`、`recorded-runner`、`recorded-scenarios`、`recorded-test`、`recorded-utils`、`recorded-websocket`）就是基于它做的录制回放测试。

## 六、其他支撑包

### `@opencode-ai/effect-drizzle-sqlite` 示例

`examples/basic.ts` 提供基础用法示例。

### `@opencode-ai/script`

共享脚本/版本工具（依赖 semver）。根级 `script/` 下的脚本（`changelog.ts`、`publish.ts`、`version.ts`、`beta.ts`、`generate.ts` 等）用到它。

### `@opencode-ai/function`

Lambda / Cloudflare 函数入口（hono、jose、`@octokit/auth-app`）。

### `@opencode-ai/slack`

Slack bot 集成，README 说明为「为 opencode 创建线程化对话的 Slack bot」。

## 七、使用案例

### 案例 1：自定义工具插件

```ts
// .opencode/tool/my-tool.ts（概念示意）
import { Tool } from "@opencode-ai/plugin/tool"

export const myTool = Tool.make({
  name: "my_tool",
  description: "做某件事",
  input: { query: "string" },
  output: { result: "string" },
  execute: async (input) => {
    return { result: `处理了: ${input.query}` }
  },
})
```

### 案例 2：配置文件

```jsonc
// opencode.jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": {
      "api_key": "{env:ANTHROPIC_API_KEY}"
    }
  },
  "agent": {
    "build": {
      "model": "anthropic/claude-sonnet-4",
      "tools": { "edit": true, "bash": true }
    },
    "plan": {
      "model": "anthropic/claude-sonnet-4",
      "tools": { "edit": false, "bash": { "ask": true } }
    }
  }
}
```

### 案例 3：禁用项目配置

```bash
OPENCODE_DISABLE_PROJECT_CONFIG=1 opencode
# 项目级 opencode.json 被忽略，但全局配置仍生效
```

### 案例 4：Drizzle schema（snake_case）

```ts
const sessions = sqliteTable("session", {
  id: text().primaryKey(),
  project_id: text().notNull(),
  created_at: integer().notNull(),
  location: text(),
})
```

### 案例 5：http-recorder 录制

```ts
// 测试里录制 provider 流量成 cassette
import { HttpRecorder } from "@opencode-ai/http-recorder"

const recorder = HttpRecorder.make({ cassetteDir: "test/cassettes" })
// 后续 Effect HttpClient 调用被录制，回放时确定性复现
```

## 八、本篇小结（分）

插件、配置、存储是 OpenCode 的扩展与基础设施层：

1. **插件系统**：通过注册而非 fork 扩展，覆盖 tool / tui / shell / provider / context source。`.opencode/` 自举配置是最佳范例。
2. **配置系统**：多级发现 + 优先级合并 + policy 加载，V2 用单一 schema，snake_case 规范。
3. **存储**：Effect + Drizzle + SQLite，Bun/Node 条件实现，snake_case schema。
4. **codemode**：受限代码执行 + schema 描述工具，沙箱化模型生成代码。
5. **http-recorder**：VCR 风格录制回放，让 provider 测试确定性、不依赖网络。

至此分论篇结束。从下一篇开始进入应用与总结篇——使用指南、开发者指南、总结与展望，把前面的实现细节收束回「怎么用、怎么改、未来去哪」。

---

**导航**：[← 09 · TUI 与前端](./09-TUI与前端.md) ｜ [11 · 使用指南 →](./11-使用指南.md)
