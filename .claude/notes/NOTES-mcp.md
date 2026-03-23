# MCP 模块笔记

## 核心文件

- `packages/opencode/src/mcp/index.ts` - MCP 核心
- `packages/opencode/src/mcp/client.ts` - MCP 客户端

## MCP 服务器类型

### Local MCP
```typescript
type McpLocal = {
  type: "local"
  command: string[]        // 启动命令
  environment?: Record<string, string>
  enabled?: boolean
  timeout?: number         // 默认 60000ms
}
```

### Remote MCP
```typescript
type McpRemote = {
  type: "remote"
  url: string
  headers?: Record<string, string>
  oauth?: McpOAuth | false
  enabled?: boolean
  timeout?: number
}
```

## 配置格式

```json
{
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/path"],
      "enabled": true
    },
    "github": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-github"],
      "environment": {
        "GITHUB_TOKEN": "ghp_xxx"
      }
    },
    "custom-remote": {
      "type": "remote",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer xxx"
      }
    }
  }
}
```

## 关键函数

### 添加服务器
```typescript
await MCP.add("my-server", {
  type: "local",
  command: ["node", "server.js"]
})
```

### 连接管理
```typescript
await MCP.connect("my-server")
await MCP.disconnect("my-server")
```

### 获取工具
```typescript
const tools = await MCP.tools()
// 返回所有 MCP 服务器提供的工具
```

### OAuth 流程
```typescript
const authUrl = await MCP.startAuth("my-server")
// 用户完成授权后
await MCP.finishAuth("my-server", authCode)
```

## 工具调用流程

```
1. MCP 服务器启动/连接
2. discover: 获取工具列表
3. 工具注册到 Tool 系统
4. LLM 决定调用工具
5. 请求转发到 MCP 服务器
6. MCP 服务器执行并返回结果
7. 结果返回给 LLM
```

## MCP 工具命名

MCP 工具通常带有前缀以避免冲突：
```
{server_name}_{tool_name}

例如：
filesystem_read_file
github_create_issue
```

## 错误处理

- 连接超时：配置 `timeout` 字段
- 工具调用失败：返回错误信息
- 服务器崩溃：自动重连（可配置）

## 常用 MCP 服务器

| 服务器 | 用途 |
|--------|------|
| `@modelcontextprotocol/server-filesystem` | 文件系统访问 |
| `@modelcontextprotocol/server-github` | GitHub API |
| `@modelcontextprotocol/server-postgres` | PostgreSQL |
| `@modelcontextprotocol/server-sqlite` | SQLite |
| `@modelcontextprotocol/server-brave-search` | 网页搜索 |

## 与其他模块的关系

- **config** - MCP 配置来源
- **tool** - MCP 工具注册
- **permission** - MCP 工具权限

## 待深入问题

- [ ] MCP 资源（resources）的使用
- [ ] MCP 提示（prompts）的集成
- [ ] 多个 MCP 服务器的工具冲突处理
