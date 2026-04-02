# memory

> 跨会话持久记忆，让 Claude 在不同对话间记住用户信息和项目上下文

## 基本信息

- **类型**：MCP Server
- **官方包**：`@modelcontextprotocol/server-memory`

## 安装方式

### Claude Code

```bash
claude mcp add memory npx -y @modelcontextprotocol/server-memory
```

### 手动配置

编辑 `~/.claude/claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

## 适用场景

- 长期项目，需要 Claude 记住技术栈和架构决策
- 个性化偏好（语言、代码风格、不喜欢的做法）
- 跨会话跟踪进度

## 核心亮点

- 使用知识图谱存储，支持实体和关系
- Claude 会主动判断什么值得记忆
- 搭配 superpowers 的 auto memory 机制效果最佳

## 使用效果

第一次对话告诉 Claude "我们项目用 TypeScript + React + Prisma"，之后的对话中 Claude 会自动记住这个技术栈，不需要每次重复说明。
