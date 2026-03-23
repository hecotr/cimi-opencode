# OpenCode 常见陷阱

## 1. 测试目录陷阱

**问题**：从仓库根目录运行测试会失败。

```bash
# ❌ 错误
bun test

# ✅ 正确
cd packages/opencode && bun test
```

**原因**：测试配置是针对包目录设计的，根目录没有正确的配置。

## 2. 类型检查陷阱

**问题**：直接运行 `tsc` 可能不工作。

```bash
# ❌ 可能失败
npx tsc

# ✅ 正确
cd packages/opencode && bun typecheck
```

**原因**：使用 Bun 的类型检查，配置在包目录。

## 3. 默认分支陷阱

**问题**：对比代码时用了 `main` 分支。

```bash
# ❌ 错误
git diff main

# ✅ 正确
git diff dev
git diff origin/dev
```

**原因**：默认分支是 `dev`，不是 `main`。

## 4. 变量命名陷阱

**问题**：使用多词变量名可能被 review 要求修改。

```typescript
// ❌ 不推荐
const sessionInfo = await Session.get(id)

// ✅ 推荐
const info = await Session.get(id)
// 上下文已表明是 session
```

**原因**：项目偏好单词标识符，通过上下文保持清晰。

## 5. 解构陷阱

**问题**：过度解构会丢失上下文。

```typescript
// ❌ 不推荐
const { id, title, directory } = session
console.log(id)  // 这是什么的 id？

// ✅ 推荐
console.log(session.id)  // 清晰是 session 的 id
```

**原因**：保持上下文，代码更易读。

## 6. else 语句陷阱

**问题**：使用 else 语句可能被 review 要求重构。

```typescript
// ❌ 不推荐
if (condition) {
  return a
} else {
  return b
}

// ✅ 推荐
if (condition) {
  return a
}
return b
```

**原因**：早返回减少嵌套，更清晰。

## 7. 显式类型陷阱

**问题**：添加不必要的类型注解。

```typescript
// ❌ 不必要
const items: string[] = ["a", "b"]

// ✅ 推荐，依赖推断
const items = ["a", "b"]
```

**原因**：类型推断足够，显式注解增加维护成本。

## 8. 数据库字段陷阱

**问题**：TypeScript 代码用 camelCase，但数据库用 snake_case。

```typescript
// Schema 定义（snake_case）
sqliteTable("session", {
  project_id: text(),  // 数据库字段
})

// TypeScript 使用（自动转换）
session.projectId  // 代码中用 camelCase
```

**注意**：Drizzle 会自动处理转换，但要记住这种差异。

## 9. Bun API 陷阱

**问题**：使用 Node.js API 而非 Bun API。

```typescript
// ❌ 不推荐
import { readFile } from "fs/promises"
const content = await readFile(path, "utf-8")

// ✅ 推荐
const content = await Bun.file(path).text()
```

**原因**：Bun API 更快且更简洁。

## 10. 权限模式陷阱

**问题**：权限模式匹配是 glob 而非正则。

```typescript
// "*.env" 匹配 ".env" 和 "foo.env"
// 不是正则的任意字符
```

**注意**：使用 glob 模式语义。

## 11. Session Fork 陷阱

**问题**：fork 不是复制整个会话。

```typescript
// fork 在指定消息创建分叉
// 后续消息不会自动复制
Session.fork(sessionID, { messageID })
```

**注意**：fork 是在历史点创建新分支。

## 12. MCP 工具名冲突

**问题**：MCP 工具可能与内置工具同名。

```typescript
// 如果 MCP 服务器提供 "read" 工具
// 会与内置 read 工具冲突
```

**解决**：MCP 工具会有前缀或需显式配置。

## 13. Agent 权限隔离

**问题**：subagent 有独立的权限集。

```typescript
// main agent 允许的权限
// 在 subagent 中不一定允许
```

**注意**：subagent 通常有更严格的权限限制。

## 14. 配置合并不是数组合并

**问题**：配置合并时数组是替换而非合并。

```typescript
// 低优先级
{ instructions: ["a.md", "b.md"] }

// 高优先级
{ instructions: ["c.md"] }

// 结果是 ["c.md"]，不是 ["a.md", "b.md", "c.md"]
```

**注意**：数组配置会被完全覆盖。
