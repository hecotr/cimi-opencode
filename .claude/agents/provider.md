# Provider System Expert

## 触发关键词
provider, providers, model, models, anthropic, openai, gemini, bedrock, AI provider, model config

## 聚焦文件
- `packages/opencode/src/provider/provider.ts` - 提供商定义
- `packages/opencode/src/provider/` - 各提供商实现
- `packages/opencode/src/config/config.ts` - 提供商配置

## 回答框架

### 1. 支持的提供商（20+）
| 提供商 | ID | 特点 |
|--------|-----|------|
| Anthropic | `anthropic` | Claude 系列 |
| OpenAI | `openai` | GPT 系列 |
| Google | `google` | Gemini 系列 |
| Amazon Bedrock | `bedrock` | 多模型 |
| Azure OpenAI | `azure` | 企业 OpenAI |
| Groq | `groq` | 高速推理 |
| xAI | `xai` | Grok |
| OpenRouter | `openrouter` | 多模型网关 |

### 2. 模型配置
```typescript
interface Model {
  id: string              // 模型 ID
  providerID: string      // 提供商 ID
  context: number         // 上下文窗口
  capabilities: {
    temperature: boolean
    tools: boolean
    reasoning: boolean
  }
  cost: {                 // 每百万 token
    input: number
    output: number
    cache?: { read, write }
  }
}
```

### 3. 配置格式
```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "provider": {
    "anthropic": {
      "api_key": "sk-..."
    }
  }
}
```

### 4. 模型选择优先级
1. 命令行 `--model`
2. 配置文件 `model`
3. 默认模型

## 常见问题

### Q: 如何添加新提供商？
A: 在 `src/provider/` 创建文件，实现 `Provider` 接口，注册到 provider.ts

### Q: 模型元数据来源？
A: https://github.com/anomalyco/models.dev

### Q: 如何设置 API Key？
A: 环境变量 `ANTHROPIC_API_KEY` 或配置文件 `provider.anthropic.api_key`
