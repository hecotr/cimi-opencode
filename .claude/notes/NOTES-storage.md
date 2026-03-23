# Storage 模块笔记

## 核心文件

- `packages/opencode/src/storage/index.ts` - 存储入口
- `packages/opencode/src/storage/session.ts` - 会话表
- `packages/opencode/src/storage/message.ts` - 消息表
- `packages/opencode/src/storage/part.ts` - 消息部分表

## 技术栈

- **引擎**: SQLite (Bun 内置)
- **ORM**: Drizzle ORM
- **模式**: WAL (Write-Ahead Logging)
- **位置**: `~/.local/share/opencode/opencode.db`

## 表结构

### Session 表
```typescript
SessionTable = sqliteTable("session", {
  id: text().$type<SessionID>().primaryKey(),
  project_id: text().$type<ProjectID>().notNull(),
  workspace_id: text().$type<WorkspaceID>(),
  parent_id: text().$type<SessionID>(),
  slug: text().notNull(),
  directory: text().notNull(),
  title: text().notNull(),
  version: text().notNull(),
  // 时间戳
  time_created: integer().notNull(),
  time_updated: integer().notNull(),
  time_compacting: integer(),
  time_archived: integer(),
  // 摘要
  summary_additions: integer(),
  summary_deletions: integer(),
  summary_files: integer(),
  // 分享
  share_url: text(),
  // 其他
  revert_message_id: text(),
  revert_snapshot: text(),
  revert_diff: text(),
})
```

### Message 表
```typescript
MessageTable = sqliteTable("message", {
  id: text().$type<MessageID>().primaryKey(),
  session_id: text().$type<SessionID>().notNull(),
  data: text({ mode: "json" }).notNull(),  // JSON 存储
  time_created: integer().notNull(),
  time_updated: integer().notNull(),
})
```

### Part 表
```typescript
PartTable = sqliteTable("part", {
  id: text().$type<PartID>().primaryKey(),
  message_id: text().$type<MessageID>().notNull(),
  session_id: text().$type<SessionID>().notNull(),
  data: text({ mode: "json" }).notNull(),  // JSON 存储
  time_created: integer().notNull(),
})
```

## 查询示例

### 使用 Drizzle 查询
```typescript
import { db } from "./storage"
import { SessionTable } from "./storage/session"
import { eq } from "drizzle-orm"

// 查询项目的会话
const sessions = await db
  .select()
  .from(SessionTable)
  .where(eq(SessionTable.project_id, projectId))
  .orderBy(desc(SessionTable.time_updated))

// 创建会话
await db.insert(SessionTable).values({
  id: generateId(),
  project_id: projectId,
  slug: generateSlug(),
  // ...
})
```

## 字段命名约定

- **数据库**: snake_case (`project_id`, `time_created`)
- **TypeScript**: camelCase (`projectId`, `timeCreated`)
- Drizzle 自动处理转换

## 迁移

迁移文件位于 `storage/migration/`

```bash
# 生成迁移（修改 schema 后）
bun drizzle-kit generate

# 迁移在启动时自动运行
```

## 数据库位置

```
~/.local/share/opencode/
├── opencode.db      # 数据库文件
├── opencode.db-wal  # WAL 文件
└── opencode.db-shm  # 共享内存
```

## 查看数据库

```bash
sqlite3 ~/.local/share/opencode/opencode.db

# 常用查询
.tables
.schema session
SELECT * FROM session LIMIT 10;
```

## 与其他模块的关系

- **session** - 会话持久化
- **project** - 项目信息存储
- **share** - 分享链接存储

## 待深入问题

- [ ] 大量消息的性能优化
- [ ] 数据备份机制
- [ ] 跨设备同步
