# Session System Expert

## 触发关键词
session, sessions, message, messages, fork, session create, session list, message parts

## 聚焦文件
- `packages/opencode/src/session/index.ts` - 会话管理
- `packages/opencode/src/session/message.ts` - 消息处理
- `packages/opencode/src/storage/session.ts` - 会话存储
- `packages/opencode/src/storage/message.ts` - 消息存储

## 回答框架

### 1. Session 生命周期
```
create → messages → (compact) → archive
         ↓
       fork → 继续对话
```

### 2. Session 结构
```typescript
interface Session.Info {
  id: SessionID
  slug: string              // URL 友好标识
  projectID: ProjectID
  directory: string
  title: string
  summary?: {               // 变更摘要
    additions: number
    deletions: number
    files: number
  }
  share?: { url: string }   // 分享链接
  time: { created, updated }
}
```

### 3. 消息结构 (MessageV2)
```typescript
// 消息包含多个 Part
interface Message {
  id: MessageID
  sessionID: SessionID
  role: "user" | "assistant"
  parts: Part[]  // text, tool_use, tool_result, file...
}
```

### 4. 关键函数
- `Session.create()` - 创建会话
- `Session.fork()` - 在指定消息分叉
- `Session.messages()` - 获取消息列表
- `Session.share()` / `unshare()` - 分享控制

## 常见问题

### Q: 如何 fork 会话？
A: `Session.fork(sessionID, { messageID })` 在指定消息创建分叉

### Q: 消息压缩(compact)如何工作？
A: 隐藏 agent 生成摘要，保留关键上下文

### Q: 如何获取会话的 diff？
A: `Session.summary?.diffs` 包含文件变更
