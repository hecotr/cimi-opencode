# Session 模块笔记

## 核心文件

- `packages/opencode/src/session/index.ts` - 会话管理
- `packages/opencode/src/session/message.ts` - 消息处理
- `packages/opencode/src/storage/session.ts` - 会话存储

## Session 结构

```typescript
interface Session.Info {
  id: SessionID            // 唯一标识
  slug: string             // URL 友好 ID
  projectID: ProjectID     // 所属项目
  workspaceID?: WorkspaceID
  directory: string        // 工作目录
  title: string            // 会话标题
  summary?: {              // 变更摘要
    additions: number
    deletions: number
    files: number
    diffs?: FileDiff[]
  }
  share?: { url: string }  // 分享链接
  time: {
    created: number
    updated: number
    compacting?: number
    archived?: number
  }
  revert?: {               // 回滚信息
    messageID: MessageID
    snapshot?: string
    diff?: string
  }
}
```

## 消息结构 (MessageV2)

```typescript
interface Message {
  id: MessageID
  sessionID: SessionID
  role: "user" | "assistant"
  parts: Part[]
  time: { created: number }
}

// Part 类型
type Part =
  | TextPart      // { type: "text", text: string }
  | ToolUsePart   // { type: "tool_use", name, input }
  | ToolResultPart // { type: "tool_result", toolUseID, content }
  | FilePart      // { type: "file", name, content }
  | ImagePart     // { type: "image", source }
```

## 关键函数

### 创建会话
```typescript
const session = await Session.create({
  projectID,
  directory: "/path/to/project",
  title: "New Session"
})
```

### 获取消息
```typescript
const messages = await Session.messages(sessionID)
```

### Fork 会话
```typescript
// 在指定消息创建分叉
const forked = await Session.fork(sessionID, {
  messageID: "msg_xxx"
})
```

### 分享会话
```typescript
const { url } = await Session.share(sessionID)
await Session.unshare(sessionID)
```

## 生命周期

```
create
   │
   ▼
messages ◄──────────┐
   │                │
   ▼                │
(compact) ──────────┤  压缩旧消息
   │                │
   ▼                │
fork ───────────────┘  从历史点分叉
   │
   ▼
archive
```

## 消息压缩

当上下文过长时，系统会压缩旧消息：
1. 隐藏 agent 生成摘要
2. 保留关键上下文
3. 更新 `time.compacting`

## 与其他模块的关系

- **storage** - 持久化
- **agent** - agent 处理消息
- **tool** - 工具调用记录
- **share** - 分享功能

## 待深入问题

- [ ] 消息压缩的详细算法
- [ ] fork 后的消息继承
- [ ] summary 的生成方式
