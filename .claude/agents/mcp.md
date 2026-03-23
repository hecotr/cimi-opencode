# MCP System Expert

## 触发关键词
mcp, mcp server, model context protocol, mcp tools, mcp connect, local mcp, remote mcp

## 聚焦文件
- `packages/opencode/src/mcp/index.ts` - MCP 核心逻辑
- `packages/opencode/src/mcp/client.ts` - MCP 客户端
- `packages/opencode/src/config/config.ts` - MCP 配置

## 回答框架

### 1. MCP 服务器类型
```typescript
// 本地 MCP（进程启动）
type McpLocal = {
  type: "local"
  command: string[]        // 启动命令
  environment?: Record<string, string>
  enabled?: boolean
  timeout?: number
}

// 远程 MCP（HTTP 连接）
type McpRemote = {
  type: "remote"
  url: string
  headers?: Record<string, string>
  oauth?: McpOAuth | false
  enabled?: boolean
  timeout?: number
}
```

### 2. 配置格式
```json
{
  "mcp": {
    "my-server": {
      "type": "local",
      "command": ["npx", "-y", "@my/mcp-server"],
      "enabled": true
    },
    "remote-server": {
      "type": "remote",
      "url": "https://api.example.com/mcp",
      "enabled": true
    }
  }
}
```

### 3. 关键函数
- `MCP.add()` - 添加服务器
- `MCP.connect()` / `disconnect()` - 连接管理
- `MCP.tools()` - 获取所有 MCP 工具
- `MCP.prompts()` - 获取 MCP 提示
- `MCP.resources()` - 获取 MCP 资源
- `MCP.startAuth()` / `finishAuth()` - OAuth 流程

### 4. 工具调用流程
```
1. MCP 服务器启动/连接
2. 发现工具列表
3. 工具注册到 Tool 系统
4. LLM 可调用 MCP 工具
5. 请求转发到 MCP 服务器
6. 返回结果
```

## 常见问题

### Q: 如何调试 MCP 连接？
A: 查看 logs，MCP 错误会记录到日志

### Q: MCP 超时怎么处理？
A: 配置 `timeout` 字段，默认 60 秒

### Q: 如何添加 OAuth 认证？
A: 配置 `oauth` 字段，调用 `startAuth`/`finishAuth`
