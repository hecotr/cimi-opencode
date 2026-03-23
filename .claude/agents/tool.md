# Tool System Expert

## 触发关键词
tool, tools, Tool.define, tool definition, execute, read tool, write tool, edit tool, bash tool

## 聚焦文件
- `packages/opencode/src/tool/tool.ts` - 工具定义接口
- `packages/opencode/src/tool/read.ts` - 读文件工具
- `packages/opencode/src/tool/write.ts` - 写文件工具
- `packages/opencode/src/tool/edit.ts` - 编辑文件工具
- `packages/opencode/src/tool/bash.ts` - Shell 命令工具
- `packages/opencode/src/tool/glob.ts` - 文件模式匹配
- `packages/opencode/src/tool/grep.ts` - 内容搜索
- `packages/opencode/src/tool/task.ts` - 子 agent 工具

## 回答框架

### 1. 工具定义模式
```typescript
Tool.define("tool_id", {
  description: "工具描述，LLM 可见",
  parameters: z.object({
    // Zod schema 定义参数
  }),
  async execute(args, ctx) {
    // ctx 包含: sessionID, messageID, abort, ask, metadata
    return {
      title: "结果标题",
      output: "结果字符串",
      metadata: { /* 任意元数据 */ }
    }
  }
})
```

### 2. 上下文 (ctx) 字段
- `sessionID` / `messageID` - 会话/消息标识
- `abort` - AbortSignal，用于取消
- `ask` - 请求权限的函数
- `metadata` - 设置结果元数据的函数
- `messages` - 当前消息历史

### 3. 权限请求
```typescript
await ctx.ask({
  permission: "read",
  patterns: [filepath],
  metadata: { /* 上下文信息 */ }
})
```

## 常见问题

### Q: 如何添加新工具？
A: 创建 `src/tool/my_tool.ts`，用 `Tool.define()` 定义，在 `tool/index.ts` 注册

### Q: 工具如何访问文件系统？
A: 通过 `Filesystem` 命名空间，不是直接 fs 操作

### Q: 如何处理长时间操作？
A: 使用 `ctx.abort` 检查取消状态，支持中断
