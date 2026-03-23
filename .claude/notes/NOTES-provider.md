# Provider 模块笔记

## 核心文件

- `packages/opencode/src/provider/provider.ts` - 提供商定义
- `packages/opencode/src/provider/` - 各提供商实现

## 支持的提供商

### 主要提供商
| ID | 名称 | 特点 |
|----|------|------|
| `anthropic` | Anthropic | Claude 系列 |
| `openai` | OpenAI | GPT 系列 |
| `google` | Google | Gemini 系列 |
| `bedrock` | Amazon Bedrock | 多模型托管 |

### 高性能提供商
| ID | 名称 | 特点 |
|----|------|------|
| `groq` | Groq | 极速推理 |
| `cerebras` | Cerebras | 高速 |

### 聚合提供商
| ID | 名称 | 特点 |
|----|------|------|
| `openrouter` | OpenRouter | 多模型网关 |
| `together` | Together AI | 开源模型 |

### 其他
`azure`, `vertex`, `mistral`, `xai`, `cohere`, `deepinfra`, `perplexity`, `vercel`, `gitlab`, `copilot`, `opencode`

## Model 结构

```typescript
interface Model {
  id: string              // 模型 ID
  providerID: string      // 提供商 ID
  name: string            // 显示名称
  description?: string
  context: number         // 上下文窗口大小
  capabilities: {
    temperature: boolean  // 支持温度
    top_p: boolean        // 支持 top_p
    reasoning: boolean    // 支持推理
    tools: boolean        // 支持工具
  }
  cost: {                 // 每百万 token 成本
    input: number
    output: number
    cache?: {
      read: number
      write: number
    }
  }
  options?: Record<string, any>
  variants?: Record<string, VariantConfig>
}
```

## 配置格式

```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "provider": {
    "anthropic": {
      "api_key": "sk-ant-..."
    },
    "openai": {
      "api_key": "sk-..."
    }
  }
}
```

## 模型 ID 格式

```
provider/model

例如：
- anthropic/claude-sonnet-4-6
- openai/gpt-4o
- google/gemini-2.0-flash
```

## API Key 配置优先级

1. 配置文件 `provider.{id}.api_key`
2. 环境变量（提供商特定，如 `ANTHROPIC_API_KEY`）

## 模型元数据来源

https://github.com/anomalyco/models.dev

## 与其他模块的关系

- **config** - 配置加载
- **session** - session 使用模型
- **agent** - agent 可指定模型

## 待深入问题

- [ ] 添加新提供商的完整流程
- [ ] 流式响应的处理
- [ ] 错误重试机制
