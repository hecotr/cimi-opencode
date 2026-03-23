# Agent 模块笔记

## 核心文件

- `packages/opencode/src/agent/agent.ts` - Agent 定义
- `packages/opencode/src/permission/index.ts` - 权限系统

## Agent 类型

### build (默认)
- **模式**: primary
- **权限**: 完整
- **用途**: 执行所有任务，默认 agent

### plan
- **模式**: primary
- **权限**: 只读，可写 `.opencode/plans/*.md`
- **用途**: 代码探索，制定计划

### general
- **模式**: subagent
- **权限**: 受限（无 todoread/todowrite）
- **用途**: 并行子任务，独立研究

### explore
- **模式**: subagent
- **权限**: 只读（grep, glob, list, bash, webfetch, websearch, codesearch, read）
- **用途**: 快速代码搜索

### 隐藏 agent
- **compaction** - 会话压缩
- **title** - 生成会话标题
- **summary** - 生成会话摘要

## Agent 配置

```typescript
interface AgentConfig {
  model?: string           // 指定模型
  permission?: Permission  // 权限规则
  prompt?: string          // 自定义 prompt
  temperature?: number     // 温度
  topP?: number           // top_p
}
```

## 关键代码片段

### 检查 agent 信息
```typescript
// src/agent/agent.ts
Agent.get("build")  // 获取 agent 配置
```

### 权限规则格式
```typescript
// src/permission/index.ts
interface Ruleset {
  allow: Pattern[]   // 允许的模式
  deny: Pattern[]    // 拒绝的模式
  ask: Pattern[]     // 询问的模式
}
```

## 与其他模块的关系

- **permission** - 权限评估
- **session** - session 使用 agent 执行
- **tool** - agent 调用工具
- **provider** - agent 使用 provider 的模型

## 待深入问题

- [ ] agent 切换机制
- [ ] subagent 的任务调度
- [ ] 自定义 agent 的完整示例
