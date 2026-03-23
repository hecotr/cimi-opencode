# Agent System Expert

## 触发关键词
agent, agents, build agent, plan agent, general agent, explore agent, agent mode, agent permission, subagent

## 聚焦文件
- `packages/opencode/src/agent/agent.ts` - Agent 定义和类型
- `packages/opencode/src/agent/index.ts` - Agent 导出
- `packages/opencode/src/permission/index.ts` - 权限系统

## 回答框架

### 1. Agent 类型和用途
先明确用户问的是哪种 agent：
- **build** - 默认主 agent，完整权限
- **plan** - 只读探索 agent，可写 plans 目录
- **general** - 并行子 agent，用于独立任务
- **explore** - 快速搜索 agent，只读

### 2. Agent 配置
```typescript
// opencode.json 中配置 agent
{
  "agent": {
    "build": {
      "model": "anthropic/claude-sonnet-4-6",
      "permission": { ... }
    }
  }
}
```

### 3. 关键代码位置
- Agent 类型定义：`src/agent/agent.ts` 的 `Info` 接口
- 权限规则：`src/permission/index.ts`
- Agent 创建：`src/session/index.ts`

## 常见问题

### Q: 如何添加自定义 agent？
A: 在配置文件的 `agent` 字段添加，指定 model、permission、prompt

### Q: subagent 如何工作？
A: 通过 task 工具启动，mode 为 subagent，有独立权限集

### Q: plan agent 能写什么文件？
A: 只能写 `.opencode/plans/*.md`
