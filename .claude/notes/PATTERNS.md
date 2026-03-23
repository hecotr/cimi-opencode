# OpenCode 设计模式

## 1. Namespace 组织模式

所有主要模块使用 TypeScript namespace 组织，而非纯函数/类。

```typescript
export namespace Tool {
  export interface Info { ... }
  export interface Context { ... }
  export function define() { ... }
}

export namespace Session {
  export interface Info { ... }
  export function create() { ... }
  export function list() { ... }
}
```

**优点**：
- 相关类型和函数聚合
- 避免命名冲突
- IDE 自动补全友好

## 2. 工具定义模式

使用 `Tool.define()` + Zod schema 定义工具。

```typescript
Tool.define("tool_id", {
  description: "工具描述",
  parameters: z.object({
    filePath: z.string().describe("文件路径"),
    // ...
  }),
  async execute(args, ctx) {
    return { title, output, metadata }
  }
})
```

**约定**：
- 参数用 Zod 定义，自动验证和生成 schema
- ctx 包含会话上下文和权限请求
- 返回 `{ title, output, metadata }` 结构

## 3. 事件总线模式

使用 `BusEvent.define()` 定义事件，`Bus.publish/subscribe` 通信。

```typescript
// 定义事件
const SessionCreated = BusEvent.define("session.created", z.object({
  info: Session.Info
}))

// 发布
Bus.publish(SessionCreated, { info })

// 订阅
Bus.subscribe(SessionCreated, (event) => { ... })
```

**用途**：
- 模块解耦
- 异步通知
- 状态同步

## 4. Effect 状态管理

使用 Effect 库的 `Instance.state()` 进行延迟初始化。

```typescript
const state = Instance.state(async () => {
  // 只在首次访问时初始化
  const db = await initDatabase()
  return { db }
})

// 使用时
const { db } = await state.get()
```

**优点**：
- 延迟初始化
- 自动缓存
- 类型安全

## 5. 权限评估模式

基于规则的权限评估，支持模式匹配。

```typescript
// 配置规则
{
  permission: {
    "read": { "*.env": "deny", "*": "allow" },
    "bash": "ask"
  }
}

// 评估流程
1. 遍历规则
2. 匹配 pattern
3. 返回 action (allow/deny/ask)
```

## 6. 配置合并模式

多层配置按优先级合并，对象深度合并。

```
远程 < 全局 < 环境 < 项目 < 目录 < 内联 < 托管
```

```typescript
// 深度合并
merge(remoteConfig, globalConfig, projectConfig)
```

## 7. 消息结构模式

消息由多个 Part 组成，支持多种类型。

```typescript
interface Message {
  parts: Part[]  // text | tool_use | tool_result | file
}
```

**Part 类型**：
- `text` - 文本内容
- `tool_use` - 工具调用
- `tool_result` - 工具结果
- `file` - 文件附件

## 8. Provider 抽象模式

统一的 Provider 接口，适配多种 AI 服务。

```typescript
interface Provider {
  id: string
  models: Model[]
  chat(params): Promise<Response>
  // ...
}
```

**支持**：
- Anthropic, OpenAI, Google, Bedrock...
- OpenRouter, Groq, xAI...

## 9. LSP 集成模式

Language Server 按需启动，文件级别通知。

```typescript
interface LSPServer {
  extensions: string[]
  root(file): Promise<string>
  spawn(root): Promise<Process>
}
```

**生命周期**：
1. 打开文件 → `touchFile()`
2. 检测语言 → 查找 LSP
3. 启动服务器 → 初始化
4. 获取诊断/其他信息

## 10. MCP 集成模式

MCP 工具自动注册，透明调用。

```typescript
// MCP 配置
{ "mcp": { "server": { type: "local", command: [...] } } }

// 工具自动发现并注册
// LLM 可直接调用 MCP 工具
```
