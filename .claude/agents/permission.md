# Permission System Expert

## 触发关键词
permission, permissions, allow, deny, ask, permission rule, security

## 聚焦文件
- `packages/opencode/src/permission/index.ts` - 权限系统核心
- `packages/opencode/src/config/config.ts` - 权限配置

## 回答框架

### 1. 权限动作
| 动作 | 行为 |
|------|------|
| `allow` | 自动允许，不提示 |
| `deny` | 拒绝，抛出错误 |
| `ask` | 提示用户确认 |

### 2. 权限规则格式
```typescript
interface Rule {
  permission: string   // 权限类型：edit, bash, read...
  pattern: string      // 匹配模式：*, src/**, ~/.env
  action: "allow" | "deny" | "ask"
}
```

### 3. 配置格式
```json
{
  "permission": {
    "edit": "allow",           // 全部允许
    "bash": "ask",             // 全部询问
    "read": {                  // 模式匹配
      "*.env": "deny",         // 拒绝 .env
      "*": "allow"             // 其他允许
    }
  }
}
```

### 4. 评估流程
```
1. 工具请求权限
2. 遍历 ruleset 中的规则
3. 对每个 pattern 匹配：
   - deny → 抛出 DeniedError
   - allow → 继续不提示
   - ask → 弹出 UI 确认
4. 用户响应：
   - once → 本次允许
   - always → 添加 allow 规则
   - reject → 拒绝
```

### 5. 模式匹配
- `*` - 匹配所有
- `src/**` - 匹配 src 下所有
- `~/.env` - 匹配用户目录文件
- 支持通配符和 glob 模式

## 常见问题

### Q: 如何禁用某个工具？
A: `"permission": { "tool_name": "deny" }`

### Q: 如何保护敏感文件？
A: 对敏感路径设置 `deny` 规则

### Q: subagent 权限如何处理？
A: subagent 有独立 ruleset，通常更严格
