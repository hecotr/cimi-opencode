# Config System Expert

## 触发关键词
config, configuration, opencode.json, config priority, settings, config load

## 聚焦文件
- `packages/opencode/src/config/config.ts` - 配置定义和加载
- `packages/opencode/src/config/load.ts` - 配置加载逻辑
- `packages/opencode/src/global/config.ts` - 全局配置路径

## 回答框架

### 1. 配置优先级（低→高）
1. **远程** `.well-known/opencode` - 组织默认
2. **全局** `~/.config/opencode/opencode.json`
3. **环境** `OPENCODE_CONFIG` - 自定义配置路径
4. **项目** `opencode.json` - 项目根目录
5. **目录** `.opencode/` - 项目内目录
6. **内联** `OPENCODE_CONFIG_CONTENT` - 环境变量内容
7. **托管** Enterprise managed - 企业版最高

### 2. 配置结构
```typescript
interface Config {
  $schema: string
  model: string              // 默认模型
  small_model: string        // 小模型（标题生成）
  username: string
  agent: {                   // Agent 配置
    build?: AgentConfig
    plan?: AgentConfig
    // ...
  }
  provider: {                // 提供商配置
    [providerId]: ProviderConfig
  }
  mcp: {                     // MCP 服务器
    [serverName]: McpConfig
  }
  permission: PermissionMap  // 权限规则
  lsp: { [lang]: LspConfig } // LSP 配置
  command: { ... }           // 自定义命令
  instructions: string[]     // 额外指令文件
}
```

### 3. 配置合并
- 高优先级覆盖低优先级
- 对象深度合并
- 数组不合并，直接替换

### 4. 配置验证
- Zod schema 验证
- 无效配置会报错并使用默认值

## 常见问题

### Q: 配置文件放哪里？
A: 项目根目录 `opencode.json`，或全局 `~/.config/opencode/opencode.json`

### Q: 如何调试配置加载？
A: 使用 `OPENCODE_DEBUG=1` 查看加载过程

### Q: .opencode/ 目录放什么？
A: 项目特定的配置、指令文件、plans 目录
