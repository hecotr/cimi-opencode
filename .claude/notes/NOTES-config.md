# Config 模块笔记

## 核心文件

- `packages/opencode/src/config/config.ts` - 配置定义
- `packages/opencode/src/config/load.ts` - 配置加载

## 配置优先级（低→高）

1. **远程** `.well-known/opencode`
   - 组织级默认配置
   - 从远程服务器获取

2. **全局** `~/.config/opencode/opencode.json`
   - 用户级配置
   - 跨项目共享

3. **环境** `OPENCODE_CONFIG`
   - 自定义配置文件路径
   - 环境变量覆盖

4. **项目** `opencode.json`
   - 项目根目录
   - 项目特定配置

5. **目录** `.opencode/`
   - 项目内目录
   - 可包含多个配置文件

6. **内联** `OPENCODE_CONFIG_CONTENT`
   - 环境变量直接配置
   - 最高运行时覆盖

7. **托管** Enterprise managed
   - 企业版功能
   - 最高优先级

## 配置结构

```typescript
interface Config {
  $schema: string
  model: string              // 默认模型
  small_model: string        // 小模型（标题生成等）
  username: string           // 用户名

  agent: {                   // Agent 配置
    build?: AgentConfig
    plan?: AgentConfig
    general?: AgentConfig
    explore?: AgentConfig
    [key: string]: AgentConfig  // 自定义 agent
  }

  provider: {                // 提供商配置
    [providerId]: {
      api_key?: string
      base_url?: string
      // 其他提供商特定配置
    }
  }

  mcp: {                     // MCP 服务器
    [serverName]: McpLocal | McpRemote
  }

  permission: PermissionMap  // 权限规则

  lsp: {                     // LSP 配置
    [language]: {
      command?: string[]
      // ...
    }
  }

  command: {                 // 自定义命令
    [name]: {
      description: string
      prompt: string
    }
  }

  instructions: string[]     // 额外指令文件
  plugin: string[]           // 插件路径
}
```

## 配置合并规则

- **对象**: 深度合并
- **数组**: 替换而非合并
- **基本类型**: 高优先级覆盖

```typescript
// 例子
merge(
  { a: 1, b: { c: 2 } },
  { a: 3, b: { d: 4 } }
)
// 结果: { a: 3, b: { c: 2, d: 4 } }
```

## 权限配置格式

```typescript
// 简单形式
permission: {
  "edit": "allow",
  "bash": "ask"
}

// 模式匹配
permission: {
  "read": {
    "*.env": "deny",
    "*": "allow"
  }
}
```

## 调试配置

```bash
OPENCODE_DEBUG=1 bun dev
```

## 与其他模块的关系

- **provider** - 提供商配置
- **mcp** - MCP 服务器配置
- **permission** - 权限规则
- **lsp** - LSP 配置

## 待深入问题

- [ ] 远程配置的获取机制
- [ ] 配置验证错误处理
- [ ] 热重载配置
