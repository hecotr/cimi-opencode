# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 在此代码仓库中工作时提供指导。

## 项目概述

OpenCode 是一个开源的 AI 编程助手，类似于 Claude Code。主要特点：100% 开源、支持多提供商（20+ AI 提供商）、内置 LSP 支持、客户端/服务器架构、终端 UI 前端。

## 常用命令

### 开发

```bash
# 安装依赖
bun install

# 启动 TUI 开发模式（默认在 packages/opencode 目录运行）
bun dev
bun dev <directory>    # 在指定目录运行
bun dev .              # 在仓库根目录运行

# 启动 API 服务器（无头模式，端口 4096）
bun dev serve
bun dev serve --port 8080

# 启动服务器并打开 Web 界面
bun dev web
```

### 构建

```bash
# 构建独立可执行文件
./packages/opencode/script/build.ts --single

# 运行构建的可执行文件
./packages/opencode/dist/opencode-<platform>/bin/opencode
# 平台示例：darwin-arm64, linux-x64, windows-x64
```

### 测试与类型检查

```bash
# 在 packages/opencode 目录运行测试
cd packages/opencode && bun test

# 运行单个测试文件
cd packages/opencode && bun test test/tool/grep.test.ts

# 类型检查（必须在包目录运行，不能在根目录）
cd packages/opencode && bun typecheck

# 从根目录检查所有包的类型
bun turbo typecheck
```

### Web/桌面应用开发

```bash
# Web 应用（需要先运行 `bun dev serve`）
bun run --cwd packages/app dev

# 桌面应用 (Tauri)
bun run --cwd packages/desktop tauri dev

# 桌面应用（仅 Web，无原生壳）
bun run --cwd packages/desktop dev
```

### SDK 生成

当修改 API (`packages/opencode/src/server/server.ts`) 后：

```bash
./script/generate.ts
```

## 架构

### Monorepo 结构

- `packages/opencode` - 核心 CLI、服务器和业务逻辑
- `packages/app` - 共享 Web UI 组件 (SolidJS)
- `packages/desktop` - 原生桌面应用 (Tauri)
- `packages/sdk` - JavaScript/TypeScript SDK
- `packages/plugin` - 插件系统 (`@opencode-ai/plugin`)
- `packages/ui` - UI 组件库

### 核心包 (`packages/opencode/src/`)

主要模块：

- `agent/` - Agent 定义（build、plan、general、explore），每个 Agent 有不同的权限和能力
- `provider/` - AI 提供商集成（Anthropic、OpenAI、Google、Bedrock 等），提供商元数据来自 https://github.com/anomalyco/models.dev
- `tool/` - 内置工具（read、write、edit、bash、glob、grep、webfetch、websearch 等），使用 `Tool.define()` 和 Zod schema 定义
- `session/` - 会话管理、消息处理、LLM 交互
- `lsp/` - Language Server Protocol 支持
- `mcp/` - Model Context Protocol 服务器集成
- `cli/` - CLI 命令（run、serve、mcp、pr 等）
- `config/` - 配置加载，优先级：remote .well-known < global < project < .opencode/ < inline
- `permission/` - 权限系统，控制 Agent 可使用的工具
- `storage/` - SQLite 数据库 (Drizzle ORM)

### 工具定义模式

使用 `Tool.define()` 和 Zod schema 定义工具：

```typescript
Tool.define("tool_id", async (initCtx) => ({
  description: "工具描述",
  parameters: z.object({ ... }),
  execute: async (args, ctx) => ({
    title: "结果标题",
    metadata: { ... },
    output: "结果字符串"
  })
}))
```

### Agent 类型

- `build` - 默认 Agent，拥有完整权限
- `plan` - 只读 Agent，用于代码探索
- `general` - 子 Agent，用于并行任务执行
- `explore` - 仅搜索 Agent

### 配置优先级

1. 远程 `.well-known/opencode`（组织默认）
2. 全局配置 (`~/.config/opencode/opencode.json`)
3. 自定义配置 (`OPENCODE_CONFIG`)
4. 项目配置 (`opencode.json`)
5. `.opencode/` 目录配置
6. 内联配置 (`OPENCODE_CONFIG_CONTENT`)
7. 托管配置（企业版，最高优先级）

## 代码风格

来自 AGENTS.md，遵循以下模式：

- **命名**：默认使用单字标识符，仅在单字不清晰时使用多字
- **解构**：避免不必要的解构，使用点号保持上下文
- **变量**：优先使用 `const`，使用三元表达式或早返回替代重新赋值
- **控制流**：避免 `else` 语句，优先早返回
- **类型**：依赖类型推断，避免显式类型注解（除非必要）
- **运行时**：尽可能使用 Bun API（如 `Bun.file()`）
- **数据库**：Drizzle schema 字段名使用 snake_case
- **测试**：避免 mock，测试实际实现，只能从包目录运行测试

## 重要说明

- 默认分支是 `dev`，对比代码时使用 `dev` 或 `origin/dev`，不要用 `main`
- 测试不能从仓库根目录运行，必须在包目录（如 `packages/opencode`）运行
- 从包目录运行 `bun typecheck`，不要直接运行 `tsc`
- 重新生成 JavaScript SDK，运行 `./packages/sdk/js/script/build.ts`
- 适用时使用并行工具调用

## 调试

调试时使用 `bun run --inspect=ws://localhost:6499/ dev` 并附加调试器。VSCode 配置见 `.vscode/launch.example.json`。

如果运行 TUI 时服务端代码断点不触发，使用 `bun dev spawn` 替代 `bun dev`，或分别调试服务器和 TUI。
