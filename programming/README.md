# 编程开发

Claude Code 编程开发相关的 Skills、Plugins、MCP Servers 和 Hooks。

---

## Skills & Plugins

### superpowers

> 完整的 AI 辅助软件开发工作流，从需求到上线的全流程 skill 套件

- **安装**：`/plugin install superpowers@claude-plugins-official`
- **详细介绍**：[superpowers.md](superpowers.md)

---

## MCP Servers

### context7

> 实时拉取最新库文档，解决 Claude 训练数据过时的问题

- **安装**：见 [context7.md](context7.md)

### memory

> 跨会话持久记忆，让 Claude 记住你的偏好和项目上下文

- **安装**：见 [memory.md](memory.md)

### fetch

> 让 Claude 抓取任意 URL 内容并转为 Markdown

- **安装**：见 [fetch.md](fetch.md)

### sequential-thinking

> 强制 Claude 分步骤显式推理，适合复杂多步任务

- **安装**：见 [sequential-thinking.md](sequential-thinking.md)

---

## Hooks

### PostToolUse 自动 Lint

> 每次 Claude 修改文件后自动触发 lint

- **配置**：见 [auto-lint-hook.md](auto-lint-hook.md)

### SessionStart 注入项目上下文

> 会话开始时自动读取项目状态

- **配置**：见 [session-start-hook.md](session-start-hook.md)
