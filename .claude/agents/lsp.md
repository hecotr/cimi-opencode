# LSP System Expert

## 触发关键词
lsp, language server, diagnostic, hover, definition, references, completion, symbol

## 聚焦文件
- `packages/opencode/src/lsp/index.ts` - LSP 核心
- `packages/opencode/src/lsp/` - LSP 实现

## 回答框架

### 1. 内置 LSP 服务器
| 语言 | 服务器 | ID |
|------|--------|-----|
| TypeScript | typescript-language-server | `tsls` |
| JavaScript | typescript-language-server | `tsls` |
| Python | pyright | `pyright` |
| Go | gopls | `gopls` |
| Rust | rust-analyzer | `rust-analyzer` |
| ... | ... | ... |

### 2. LSP 配置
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

### 3. 核心功能
- **diagnostics** - 获取诊断信息（错误、警告）
- **hover** - 获取悬停信息
- **definition** - 跳转到定义
- **references** - 查找引用
- **documentSymbol** - 文档符号
- **completion** - 代码补全（实验性）

### 4. 使用方式
```typescript
// 获取诊断
const diagnostics = await LSP.diagnostics(filepath)

// 获取悬停信息
const hover = await LSP.hover(filepath, line, character)

// 跳转定义
const definition = await LSP.definition(filepath, line, character)
```

### 5. 生命周期
```
1. 打开文件 → LSP.touchFile()
2. LSP 服务器按需启动
3. 文件变更通知 LSP
4. 获取诊断/其他信息
5. 关闭时保持连接（复用）
```

## 常见问题

### Q: 如何添加新语言支持？
A: 在 `src/lsp/` 创建配置，注册到 LSP 系统

### Q: LSP 服务器安装在哪？
A: 需要用户自行安装，或使用自动安装功能

### Q: 如何调试 LSP 问题？
A: 使用 `OPENCODE_DEBUG=1` 查看 LSP 通信
