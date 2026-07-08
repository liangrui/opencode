# 09 · TUI 与前端

> **写作定位（分）**：OpenCode 提供三种前端入口——终端 TUI、浏览器 Web App、Electron 桌面应用。本篇拆解 TUI 的 SolidJS 终端架构、Web App 的 Vite 构建、Desktop 的 Electron 打包，以及共享的 UI 组件库。

## 一、三种前端入口

| 入口 | 包 | 技术 | 定位 |
|------|----|------|------|
| 终端 TUI | `@opencode-ai/tui` | `@opentui/solid`（SolidJS for terminal） | 主力开发入口 |
| Web App | `@opencode-ai/app` | SolidJS + Vite + Tailwind | 浏览器/桌面 Web 前端 |
| 桌面应用 | `@opencode-ai/desktop` | Electron + `electron-vite` + `electron-builder` | 跨平台桌面 |

三者都通过 `@opencode-ai/sdk`（或 sdk-next）调用宿主，UI 原语来自共享的 `@opencode-ai/ui` 与 `@opencode-ai/session-ui`。

### 概念配图

![三种前端共享同一套 SDK 与 UI 组件](https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=Three%20front-end%20devices%20on%20the%20right%20(terminal%20window%2C%20browser%20window%2C%20desktop%20app%20window)%20all%20connected%20to%20a%20shared%20foundation%20on%20the%20left%20containing%20an%20SDK%20layer%20and%20a%20UI%20component%20library.%20Arrows%20flow%20from%20devices%20to%20foundation.%20Clean%20isometric%20illustration%2C%20warm%20neutral%20palette%2C%20no%20readable%20text&image_size=landscape_16_9)

> **图示说明**：三种前端（终端、浏览器、桌面）都连接到同一套 SDK 与共享 UI 组件库。这种「多前端 + 共享底座」让交互形态可按场景选择，而行为一致——它们调的是同一套网络契约层。

## 二、TUI 架构

`@opencode-ai/tui` 基于 `@opentui/solid`（SolidJS for terminal）+ `solid-js`。入口 `index.tsx` 只导出 `run` 与 `TuiInput`，主应用在 `app.tsx`。

### Provider 嵌套架构

TUI 是一个 **深度嵌套的 SolidJS Context Provider 树**。`app.tsx` 用大量 Provider 组装上下文：

```mermaid
flowchart TB
    subgraph Providers["Context Provider 树（app.tsx）"]
        ARGS["ArgsProvider"]
        CONFIG["TuiConfigProvider"]
        THEME["ThemeProvider"]
        PATHS["TuiPathsProvider"]
        STARTUP["TuiStartupProvider"]
        TERMENV["TuiTerminalEnvironmentProvider"]
        SDK["SDKProvider"]
        PROJ["ProjectProvider"]
        LOC["LocationProvider"]
        LOCAL["LocalProvider"]
        DATA["DataProvider"]
        SYNC["SyncProvider"]
        PERM["PermissionProvider"]
        EDITOR["EditorContextProvider"]
        CLIP["ClipboardProvider"]
        EXIT["ExitProvider"]
        EPI["EpilogueProvider"]
        ROUTE["RouteProvider"]
        DIALOG["DialogProvider xN"]
        TOAST["ToastProvider"]
        KV["KVProvider"]
        PROMPT["PromptRefProvider"]
        HIST["PromptHistoryProvider"]
        FREC["FrecencyProvider"]
        STASH["PromptStashProvider"]
        PLUGIN["PluginRuntimeProvider"]
        KEYMAP["OpencodeKeymapProvider"]
    end

    ROUTE --> ROUTING{路由}
    ROUTING -->|"Home"| HOME["routes/home.tsx"]
    ROUTING -->|"Session"| SESSION["routes/session/"]
```

> **图示说明**：TUI 是 SolidJS Context Provider 嵌套树。从参数、配置、主题、路径、SDK、项目、Location，到权限、编辑器、剪贴板、退出、路由、对话框、Toast、KV、Prompt 历史/频率/暂存、插件运行时、键位。路由在 `Home` 与 `Session` 间切换。每个 Provider 提供一个独立的关注点，组合出完整应用上下文。

### 目录结构

```
packages/tui/src/
├── app.tsx              # 主应用（Provider 树 + 路由）
├── index.tsx            # 入口（导出 run / TuiInput）
├── context/             # SolidJS Context 提供者（args/theme/sdk/project/route/data/...）
├── routes/              # 路由
│   ├── home.tsx
│   └── session/         # Session 视图（sidebar/footer/question/permission/dialog-*）
├── component/           # 大量 Dialog + 命令面板 + 组件
│   └── prompt/          #   输入框相关（history/frecency/stash/autocomplete/move/workspace）
├── feature-plugins/     # 功能插件槽位
│   ├── builtins.ts
│   ├── system/          #   which-key/plugins/diff-viewer/notifications
│   ├── home/            #   tips/footer
│   └── sidebar/         #   files/lsp/todo/mcp/context/footer
├── ui/                  # 基础原语（dialog/toast/link/spinner/border）
├── plugin/              # TUI 插件运行时（runtime/slots/api/adapters/command-shim）
├── config/              # 配置（index/keybind）
├── util/                # 22 个工具（selection/model/session/scroll/persistence/format/...）
├── theme/               # 主题
├── prompt/              # Prompt 相关
├── keymap.tsx           # OpencodeKeymapProvider / registerOpencodeKeymap / useBindings
├── runtime.tsx          # 运行时
├── editor.ts / editor-zed.ts   # 编辑器集成（含 Zed）
├── clipboard.ts         # 剪贴板
├── attention.ts         # 注意力提示
├── audio.ts             # 音频
└── terminal-win32.ts    # Windows 终端适配
```

### 关键 Provider 说明

| Provider | 作用 |
|----------|------|
| `SDKProvider` | 提供 `@opencode-ai/sdk` 客户端，所有业务调用走这里 |
| `DataProvider` | 拉取并缓存 Session / Message / Agent / Model 等数据 |
| `SyncProvider` | 同步 durable + live 事件流 |
| `PermissionProvider` | 处理权限请求 Dialog |
| `PluginRuntimeProvider` | TUI 插件运行时，管理插件槽位 |
| `OpencodeKeymapProvider` | 键位绑定，`which-key` 风格 |

### 路由与 Dialog

TUI 在 `Home`（会话列表）与 `Session`（会话视图）间路由。Session 视图含 sidebar、footer、question、permission 等子组件。大量 Dialog（agent/session-list/workspace-list/mcp/status/debug/theme/help/console-org 等）+ `CommandPaletteDialog` 提供命令面板。

### 键位

`keymap.tsx` 提供 `OpencodeKeymapProvider`、`registerOpencodeKeymap`、`useBindings`、`COMMAND_PALETTE_COMMAND`、`OPENCODE_BASE_MODE`。基于 `@opentui/keymap`，支持 `which-key` 风格的按键提示。

## 三、Web App

`@opencode-ai/app` 是浏览器/桌面 Web 前端，SolidJS + Vite + Tailwind。

```
packages/app/
├── src/
│   ├── app.tsx              # 主应用
│   ├── entry.tsx            # 入口
│   ├── desktop-menu.ts      # 桌面菜单
│   ├── updater.ts           # 自动更新
│   ├── theme-preload.ts     # 主题预加载
│   └── index.css
├── test-browser/            # 浏览器测试（prompt-*、session-*、toast-owner 等）
├── e2e/                     # Playwright E2E
├── index.html
├── vite.config.ts
├── playwright.config.ts
└── package.json
```

### 浏览器测试

`test-browser/` 有一组针对浏览器场景的测试：`motion-spring`、`prompt-attachments`、`prompt-persistence`、`prompt-scope`、`prompt-submission-state`、`prompt-transient-state`、`session-lineage`、`session-ownership`、`solid-virtual`、`toast-owner`。这些测试关注前端特有状态（Prompt 持久化、Session 归属、Toast owner 等）。

## 四、Desktop

`@opencode-ai/desktop` 是 Electron 桌面应用，`electron-vite` + `electron-builder`，跨平台打包（mac/win/linux）。

```
packages/desktop/
├── electron-builder.config.ts       # 打包配置
├── electron.vite.config.ts          # Vite 配置
├── scripts/
│   ├── prebuild.ts / predev.ts
│   ├── copy-icons.ts / copy-bundles.ts / copy-metainfo.ts
│   ├── finalize-latest-json.ts / finalize-latest-yml.ts
│   └── prepare.ts
├── resources/entitlements.plist     # macOS 权限
└── icons/                           # 图标
```

### 跨平台分发

README 列出下载：

| 平台 | 文件 |
|------|------|
| macOS (Apple Silicon) | `opencode-desktop-mac-arm64.dmg` |
| macOS (Intel) | `opencode-desktop-mac-x64.dmg` |
| Windows | `opencode-desktop-windows-x64.exe` |
| Linux | `.deb` / `.rpm` / `.AppImage` |

也可通过 Homebrew Cask / Scoop 安装：

```bash
brew install --cask opencode-desktop          # macOS
scoop bucket add extras; scoop install extras/opencode-desktop  # Windows
```

## 五、共享 UI 组件

### `@opencode-ai/ui`

共享 UI 组件库（SolidJS），公开 `publishConfig: public`。含主题、图标、字体、i18n、v2 组件。

### `@opencode-ai/session-ui`

共享 Session 渲染组件：markdown-stream、message-file、session-diff、pierre diff 等。这些组件在 TUI 与 Web App 间复用。

### `@opencode-ai/storybook`

基于 `storybook-solidjs-vite` 的组件 Storybook，用于组件开发与可视化。

## 六、TUI 插件运行时

`packages/tui/src/plugin/` 是 TUI 插件运行时：

| 文件 | 作用 |
|------|------|
| `runtime.tsx` | `createPluginRuntime`、`PluginRuntimeProvider`、`TuiPluginHost` |
| `slots.tsx` | 插件槽位定义 |
| `api.ts` | `createTuiApi`——TUI 插件 API |
| `adapters.tsx` | `createTuiApiAdapters`——适配器 |
| `command-shim.ts` | 命令 shim |

`feature-plugins/` 是功能插件槽位的内置实现：`system/`（which-key、plugins、diff-viewer、notifications）、`home/`（tips、footer）、`sidebar/`（files、lsp、todo、mcp、context、footer）。

## 七、编辑器集成

`editor.ts` 与 `editor-zed.ts` 提供编辑器集成，特别支持 Zed 编辑器。`clipboard.ts` 提供剪贴板（基于 `clipboardy`）。`audio.ts` 提供音频提示。`attention.ts` 提供注意力提示（如任务完成时吸引注意）。

## 八、使用案例

### 案例 1：启动 TUI 开发

```bash
# 从根目录
bun run dev
# 等价于在 packages/opencode 以 browser condition 启动 src/index.ts
```

### 案例 2：切换 Agent

在 TUI 里按 `Tab` 在 build / plan 间切换。状态由 `AgentV2` 服务持有，TUI 通过 SDK 调用 `sessions.switchAgent`。

### 案例 3：命令面板

按命令面板快捷键（`OpencodeKeymapProvider` 定义的 `COMMAND_PALETTE_COMMAND`），打开 `CommandPaletteDialog`，可搜索并执行命令。

### 案例 4：权限请求

模型要跑 bash 命令时，`PermissionProvider` 弹出 permission Dialog，用户批准后工具执行。

### 案例 5：桌面自动更新

Desktop 应用通过 `updater.ts` 检查并安装更新。

## 九、本篇小结（分）

三种前端共享同一套 SDK 与 UI 组件库，差异只在交互形态：

- **TUI**：SolidJS for terminal，深度 Provider 嵌套树 + 路由 + Dialog + 插件槽位，主力开发入口。
- **Web App**：SolidJS + Vite + Tailwind，浏览器/桌面 Web，有完整浏览器测试。
- **Desktop**：Electron 跨平台打包，自动更新。

共享的 `@opencode-ai/ui` 与 `@opencode-ai/session-ui` 让 Session 渲染、markdown 流、diff 视图等组件在多前端复用。TUI 插件运行时让功能可扩展而不改核心。

下一篇看 OpenCode 的扩展点——插件系统、配置、存储。

---

**导航**：[← 08 · Provider 与模型](./08-Provider与模型.md) ｜ [10 · Plugin 配置存储 →](./10-Plugin配置存储.md)
