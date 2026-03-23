# Permission 模块笔记

## 核心文件

- `packages/opencode/src/permission/index.ts` - 权限核心

## 权限动作

| 动作 | 行为 |
|------|------|
| `allow` | 自动允许，不提示用户 |
| `deny` | 拒绝，抛出 `DeniedError` |
| `ask` | 弹出 UI 提示用户确认 |

## 权限规则

```typescript
interface Rule {
  permission: string   // 权限类型
  pattern: string      // 匹配模式
  action: "allow" | "deny" | "ask"
}

// 示例
{ permission: "read", pattern: "*.env", action: "deny" }
{ permission: "bash", pattern: "*", action: "ask" }
```

## 配置格式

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
    "~/.ssh/*": "deny",
    "*": "allow"
  }
}
```

## 评估流程

```
1. 工具请求权限 (ctx.ask)
2. 对每个 pattern:
   a. 遍历 ruleset
   b. 匹配 pattern
   c. 如果 action = deny → 抛出 DeniedError
   d. 如果 action = allow → 继续
   e. 如果 action = ask → 弹出 UI
3. 用户响应:
   - once: 本次允许
   - always: 添加 allow 规则到 ruleset
   - reject: 拒绝
```

## 模式匹配

使用 glob 模式语义：

| 模式 | 匹配 |
|------|------|
| `*` | 所有 |
| `src/**` | src 下所有文件 |
| `*.env` | 所有 .env 文件 |
| `~/.ssh/*` | 用户 .ssh 目录 |

## Ruleset 结构

```typescript
interface Ruleset {
  allow: Pattern[]
  deny: Pattern[]
  ask: Pattern[]
}
```

## 代码示例

### 请求权限
```typescript
await ctx.ask({
  permission: "read",
  patterns: ["/path/to/file"],
  metadata: { reason: "Reading file content" }
})
```

### 检查权限
```typescript
const result = Permission.evaluate(ruleset, {
  permission: "bash",
  pattern: "rm -rf *"
})

if (result.action === "deny") {
  throw new Permission.DeniedError()
}
```

## 权限类型

| 权限 | 工具 | 说明 |
|------|------|------|
| `read` | read, ls | 读取文件 |
| `write` | write | 写入文件 |
| `edit` | edit | 编辑文件 |
| `bash` | bash | Shell 命令 |
| `external_directory` | - | 访问项目外目录 |
| `network` | webfetch, websearch | 网络访问 |

## Subagent 权限

Subagent 有独立权限集，通常更严格：
- 无 `todoread`/`todowrite`
- 可能限制文件访问范围

## 与其他模块的关系

- **tool** - 工具请求权限
- **config** - 权限配置来源
- **agent** - agent 有自己的 ruleset

## 待深入问题

- [ ] 自定义权限类型
- [ ] 权限规则的持久化
- [ ] 权限审计日志
