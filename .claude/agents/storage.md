# Storage System Expert

## 触发关键词
storage, database, sqlite, drizzle, schema, migration, session table, message table

## 聚焦文件
- `packages/opencode/src/storage/index.ts` - 存储入口
- `packages/opencode/src/storage/session.ts` - 会话表
- `packages/opencode/src/storage/message.ts` - 消息表
- `packages/opencode/src/storage/part.ts` - 消息部分表
- `packages/opencode/src/storage/migration/` - 迁移文件

## 回答框架

### 1. 数据库技术
- **引擎**: SQLite (Bun 内置)
- **ORM**: Drizzle ORM
- **模式**: WAL (Write-Ahead Logging)
- **位置**: `~/.local/share/opencode/opencode.db`

### 2. 表结构
```typescript
// 会话表
SessionTable = sqliteTable("session", {
  id: text().$type<SessionID>().primaryKey(),
  project_id: text().$type<ProjectID>().notNull(),
  slug: text().notNull(),
  directory: text().notNull(),
  title: text().notNull(),
  // snake_case 字段...
})

// 消息表
MessageTable = sqliteTable("message", {
  id: text().$type<MessageID>().primaryKey(),
  session_id: text().$type<SessionID>().notNull(),
  data: text({ mode: "json" }).notNull(),
  // ...
})

// 消息部分表
PartTable = sqliteTable("part", {
  id: text().$type<PartID>().primaryKey(),
  message_id: text().$type<MessageID>().notNull(),
  data: text({ mode: "json" }).notNull(),
  // ...
})
```

### 3. 查询模式
```typescript
// 使用 Drizzle 查询
const sessions = await db
  .select()
  .from(SessionTable)
  .where(eq(SessionTable.project_id, projectId))
```

### 4. 迁移
- 迁移文件在 `storage/migration/`
- 使用 Drizzle Kit 生成迁移
- 启动时自动运行待处理迁移

## 常见问题

### Q: 数据库文件在哪？
A: `~/.local/share/opencode/opencode.db`

### Q: 如何查看数据库内容？
A: `sqlite3 ~/.local/share/opencode/opencode.db`

### Q: 字段命名约定？
A: snake_case（如 `project_id`），TypeScript 类型用 camelCase
