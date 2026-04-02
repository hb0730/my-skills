# context7

> 实时拉取最新库文档，解决 Claude 训练数据过时的问题

## 基本信息

- **类型**：MCP Server
- **官方网站**：https://context7.com

## 安装方式

### Claude Code

```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```

### 手动配置

编辑 `~/.claude/claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

## 适用场景

- 询问任何有版本迭代的库（React、Next.js、Prisma、FastAPI、LangChain 等）
- 需要最新 API 文档时
- 避免收到已废弃 API 的回答

## 核心亮点

- 不再收到已废弃 API 的回答
- 支持几乎所有主流开源库
- 查询前会先 resolve 库 ID，结果准确
- 自动拉取最新官方文档

## 使用效果

问 "Next.js 14 的 App Router 怎么用" 时，Claude 会通过 context7 拉取最新文档，而非依赖训练数据中可能过时的信息。
