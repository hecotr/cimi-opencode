# LSP 模块笔记

## 核心文件

- `packages/opencode/src/lsp/index.ts` - LSP 核心

## 内置 LSP 服务器

| 语言 | 服务器 | 文件扩展名 |
|------|--------|-----------|
| TypeScript | typescript-language-server | .ts, .tsx |
| JavaScript | typescript-language-server | .js, .jsx |
| Python | pyright | .py |
| Go | gopls | .go |
| Rust | rust-analyzer | .rs |
| Java | jdtls | .java |
| C/C++ | clangd | .c, .cpp, .h |
| ... | ... | ... |

## LSP 配置

```typescript
interface LSPServer {
  id: string
  extensions: string[]     // 处理的文件扩展名
  root: (file: string) => Promise<string | undefined>
  spawn: (root: string) => Promise<{
    process: ChildProcess
    initialization?: Record<string, any>
  }>
}
```

## 自定义 LSP 配置

```json
{
  "lsp": {
    "custom": {
      "command": ["my-lsp-server", "--stdio"],
      "extensions": [".custom"]
    }
  }
}
```

## 核心功能

### 诊断 (Diagnostics)
```typescript
const diagnostics = await LSP.diagnostics(filepath)
// 返回: { file, line, character, message, severity }[]
```

### 悬停 (Hover)
```typescript
const hover = await LSP.hover(filepath, line, character)
// 返回: { contents: string, range?: Range }
```

### 定义 (Definition)
```typescript
const definition = await LSP.definition(filepath, line, character)
// 返回: { uri: string, range: Range }[]
```

### 引用 (References)
```typescript
const references = await LSP.references(filepath, line, character)
// 返回: { uri: string, range: Range }[]
```

### 文档符号 (Document Symbol)
```typescript
const symbols = await LSP.documentSymbol(filepath)
// 返回: { name, kind, range, children? }[]
```

## 生命周期

```
1. 打开文件
   LSP.touchFile(filepath)
   │
   ▼
2. 检测语言 (根据扩展名)
   │
   ▼
3. 查找/启动 LSP 服务器
   - 检查是否已启动
   - 确定项目 root
   - 启动进程
   - 初始化
   │
   ▼
4. 文件通知
   - didOpen
   - didChange
   - didClose
   │
   ▼
5. 获取信息
   - diagnostics
   - hover
   - definition
   - references
```

## 服务器管理

- LSP 服务器按项目 root 分组
- 同一 root 的文件共享服务器实例
- 服务器进程复用，不会频繁启停

## 调试

```bash
OPENCODE_DEBUG=1 bun dev
# 查看 LSP 通信日志
```

## 与其他模块的关系

- **tool** - LSP 工具提供 LSP 功能
- **config** - LSP 配置来源
- **file** - 文件变更通知 LSP

## 待深入问题

- [ ] 代码补全的完整支持
- [ ] 多语言项目的 LSP 协调
- [ ] LSP 服务器的自动安装
