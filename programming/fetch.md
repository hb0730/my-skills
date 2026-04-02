# fetch

> 让 Claude 抓取任意 URL 内容并转为 Markdown

## 基本信息

- **类型**：MCP Server
- **官方包**：`@modelcontextprotocol/server-fetch`

## 安装方式

### Claude Code

```bash
claude mcp add fetch npx -y @modelcontextprotocol/server-fetch
```

### 手动配置

```json
{
  "mcpServers": {
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    }
  }
}
```

## 适用场景

- 让 Claude 阅读在线文档、GitHub 链接、博客文章
- 抓取 API 文档页面
- 读取无法离线访问的资源

## 核心亮点

- 自动将 HTML 转换为 Claude 友好的 Markdown
- 比让 Claude 自己猜 URL 内容更可靠

## 使用效果

直接给 Claude 一个 URL，它会自动抓取内容并分析，无需手动复制粘贴。
