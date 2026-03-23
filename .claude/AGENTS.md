# OpenCode 项目知识索引

> 本文件为 Claude Code 提供项目上下文，始终加载。

## 项目概览

OpenCode 是开源 AI 编程助手，类 Claude Code。核心特点：
- 100% 开源
- 支持 20+ AI 提供商
- 客户端/服务器架构
- 内置 LSP/MCP 支持
- 终端 UI + Web UI

## Monorepo 结构

```
packages/
├── opencode/     # 核心：CLI、服务器、业务逻辑 ← 主要开发
├── app/          # Web UI 组件 (SolidJS)
├── desktop/      # 桌面应用 (Tauri)
├── sdk/          # JavaScript/TypeScript SDK
├── plugin/       # 插件系统 @opencode-ai/plugin
├── ui/           # UI 组件库
└── util/         # 工具函数
```

## 核心包模块地图 (`packages/opencode/src/`)

| 模块 | 职责 | 入口文件 |
|------|------|----------|
| `agent/` | Agent 定义（build/plan/general/explore） | `agent.ts` |
| `tool/` | 内置工具（read/write/edit/bash/glob/grep...） | `tool.ts` |
| `session/` | 会话管理、消息处理 | `index.ts` |
| `provider/` | AI 提供商集成 | `provider.ts` |
| `config/` | 配置加载（7 级优先级） | `config.ts` |
| `permission/` | 权限系统（allow/deny/ask） | `index.ts` |
| `storage/` | SQLite 存储（Drizzle ORM） | `index.ts` |
| `mcp/` | MCP 服务器集成 | `index.ts` |
| `lsp/` | Language Server Protocol | `index.ts` |
| `bus/` | 事件总线（pub/sub） | `index.ts` |
| `cli/` | CLI 命令 | `index.ts` |
| `server/` | HTTP API 服务器 | `server.ts` |
| `plugin/` | 插件系统 | `index.ts` |

## 关键设计模式

### 1. Namespace 模式
所有主要模块使用 TypeScript namespace 组织：
```typescript
export namespace Tool {
  export interface Info { ... }
  export function define() { ... }
}
```

### 2. 工具定义模式
```typescript
Tool.define("tool_id", {
  description: "工具描述",
  parameters: z.object({ ... }),
  async execute(args, ctx) {
    return { title, output, metadata }
  }
})
```

### 3. 事件总线模式
```typescript
Bus.publish(Session.Event.Created, { info })
Bus.subscribe(Session.Event.Updated, (event) => { ... })
```

### 4. Effect 状态管理
```typescript
const state = Instance.state(async () => ({ ... }))
```

## Agent 类型

| Agent | 模式 | 权限 | 用途 |
|-------|------|------|------|
| `build` | primary | 完整 | 默认，执行所有任务 |
| `plan` | primary | 只读 | 代码探索，可写 `.opencode/plans/*.md` |
| `general` | subagent | 受限 | 并行子任务 |
| `explore` | subagent | 只读 | 快速代码搜索 |

## 配置优先级（低→高）

1. 远程 `.well-known/opencode`
2. 全局 `~/.config/opencode/opencode.json`
3. `OPENCODE_CONFIG` 环境变量
4. 项目 `opencode.json`
5. `.opencode/` 目录配置
6. `OPENCODE_CONFIG_CONTENT`
7. 托管配置（企业版）

## 代码风格约定

- **命名**：单字标识符优先，不清晰时用多字
- **解构**：避免不必要的解构，保持上下文
- **变量**：优先 `const`，用三元/早返回替代重赋值
- **控制流**：避免 `else`，优先早返回
- **类型**：依赖推断，避免显式注解
- **运行时**：优先 Bun API（`Bun.file()`）
- **数据库**：Drizzle schema 用 snake_case
- **测试**：避免 mock，从包目录运行

## 重要提示

- 默认分支是 `dev`，对比用 `origin/dev`
- 测试必须在包目录运行：`cd packages/opencode && bun test`
- 类型检查：`cd packages/opencode && bun typecheck`
- 修改 API 后重新生成 SDK：`./script/generate.ts`

## 模块专家索引

| 领域 | Agent 文件 | 关键词 |
|------|------------|--------|
| Agent 系统 | `agents/agent.md` | agent, build, plan, general |
| 工具系统 | `agents/tool.md` | tool, define, execute |
| 会话管理 | `agents/session.md` | session, message, fork |
| AI 提供商 | `agents/provider.md` | provider, model, anthropic, openai |
| 配置系统 | `agents/config.md` | config, opencode.json, priority |
| 权限系统 | `agents/permission.md` | permission, allow, deny, ask |
| 存储系统 | `agents/storage.md` | storage, sqlite, drizzle |
| MCP 集成 | `agents/mcp.md` | mcp, server, tool |
| LSP 集成 | `agents/lsp.md` | lsp, diagnostic, hover |

## 笔记索引（懒加载）

| 笔记文件 | 内容 |
|----------|------|
| `notes/PATTERNS.md` | 项目级设计模式 |
| `notes/GOTCHAS.md` | 非直觉设计陷阱 |
| `notes/NOTES-agent.md` | Agent 模块深度笔记 |
| `notes/NOTES-tool.md` | Tool 模块深度笔记 |
| `notes/NOTES-session.md` | Session 模块深度笔记 |
| `notes/NOTES-provider.md` | Provider 模块深度笔记 |
| `notes/NOTES-config.md` | Config 模块深度笔记 |
| `notes/NOTES-permission.md` | Permission 模块深度笔记 |
| `notes/NOTES-storage.md` | Storage 模块深度笔记 |
| `notes/NOTES-mcp.md` | MCP 模块深度笔记 |
| `notes/NOTES-lsp.md` | LSP 模块深度笔记 |

## 快速命令

| 命令 | 用途 |
|------|------|
| `/onboard` | 首次全量探索项目 |
| `/explore <module>` | 深入单个模块 |
| `/ask <module> <question>` | 带上下文精准提问 |
