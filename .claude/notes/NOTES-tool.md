# Tool 模块笔记

## 核心文件

- `packages/opencode/src/tool/tool.ts` - 工具定义接口
- `packages/opencode/src/tool/index.ts` - 工具注册

## 内置工具列表

| 工具 | 用途 | 权限 |
|------|------|------|
| `read` | 读文件/目录 | read |
| `write` | 创建/写文件 | write |
| `edit` | 编辑文件 | edit |
| `bash` | Shell 命令 | bash |
| `glob` | 文件模式匹配 | 无 |
| `grep` | 内容搜索 | 无 |
| `ls` | 列目录 | 无 |
| `task` | 子 agent | 无 |
| `webfetch` | 获取网页 | 无 |
| `websearch` | 网页搜索 | 无 |
| `todo` | Todo 管理 | 无 |
| `question` | 交互提问 | 无 |
| `skill` | 执行 skill | 无 |
| `plan` | 计划模式 | 无 |
| `lsp` | LSP 操作 | 无 |

## 工具定义接口

```typescript
namespace Tool {
  interface Info<Parameters extends z.ZodType, M extends Metadata> {
    id: string
    init: (ctx?: InitContext) => Promise<{
      description: string
      parameters: Parameters
      execute(args: z.infer<Parameters>, ctx: Context): Promise<{
        title: string
        metadata: M
        output: string
        attachments?: FilePart[]
      }>
    }>
  }

  interface Context {
    sessionID: SessionID
    messageID: MessageID
    agent: string
    abort: AbortSignal
    messages: MessageV2.WithParts[]
    metadata(input: { title?: string; metadata?: M }): void
    ask(input: Permission.Request): Promise<void>
  }
}
```

## 工具定义示例

```typescript
// src/tool/read.ts
Tool.define("read", {
  description: "Read a file from the filesystem",
  parameters: z.object({
    filePath: z.string().describe("The absolute path to the file"),
    limit: z.number().optional(),
    offset: z.number().optional(),
  }),
  async execute(args, ctx) {
    // 1. 检查权限
    await ctx.ask({
      permission: "read",
      patterns: [args.filePath],
      metadata: {},
    })

    // 2. 执行操作
    const content = await Bun.file(args.filePath).text()

    // 3. 返回结果
    return {
      title: args.filePath,
      output: content,
      metadata: { path: args.filePath }
    }
  }
})
```

## 权限请求

```typescript
await ctx.ask({
  permission: "read",        // 权限类型
  patterns: [filepath],      // 匹配模式
  metadata: {                // 上下文信息
    reason: "User requested"
  }
})
```

## 添加新工具步骤

1. 创建 `src/tool/my_tool.ts`
2. 用 `Tool.define()` 定义
3. 在 `src/tool/index.ts` 导入
4. 添加必要的权限检查

## 与其他模块的关系

- **permission** - 权限请求
- **session** - 工具调用记录到消息
- **mcp** - MCP 工具也注册到此系统

## 待深入问题

- [ ] 工具调用的完整流程
- [ ] batch 工具的并行执行
- [ ] 工具结果的格式化
