# Ask Command

带上下文的精准提问，获得针对特定模块的答案。

## 用法

```
/ask <module> <question>
```

示例：
- `/ask tool 如何定义新工具`
- `/ask session fork 是如何工作的`
- `/ask permission 如何添加自定义权限规则`
- `/ask config 配置优先级是什么`

## 执行步骤

1. **加载上下文**
   - 读取 `.claude/agents/<module>.md` 获取聚焦文件
   - 读取 `.claude/notes/NOTES-<module>.md` 获取已有知识
   - 读取 `.claude/notes/PATTERNS.md` 获取设计模式上下文
   - 读取 `.claude/notes/GOTCHAS.md` 获取常见陷阱

2. **定位相关代码**
   - 根据问题关键词搜索代码
   - 聚焦在模块相关文件
   - 避免偏离主题

3. **分析并回答**
   - 先给直接答案
   - 提供代码示例
   - 引用相关文件位置
   - 说明注意事项

4. **更新知识**
   - 如果发现新知识，更新笔记文件

## 回答格式

```markdown
## 答案

[直接回答问题]

## 代码示例

```typescript
// 相关代码
```

## 相关文件

- `path/to/file.ts:line` - 说明

## 注意事项

- [需要特别注意的点]

## 扩展阅读

- [相关概念或模块]
```

## 注意事项

- 回答要精准，不要泛泛而谈
- 必须引用具体文件位置
- 如果问题超出模块范围，说明边界
- 如果知识库中已有答案，直接引用
