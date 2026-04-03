# my-skills

> 自用精选 Claude Code Skills、MCP Servers、Hooks 和配置，拿来就用。

## 📚 分类导航

| 分类 | 说明 |
|------|------|
| [🛠️ 编程开发](programming/) | Skills、MCP Servers、Hooks |
| [📝 内容创作](content-creation/) | 文档生成、翻译等工具 |
| [⚙️ 产品使用](product-usage/) | 配置指南、使用技巧 |

---

## 📦 收录列表

### 🛠️ 编程开发

#### Skills & Plugins

- [superpowers](programming/superpowers.md) - 完整开发工作流 skill 套件
- [frontend-design](programming/frontend-design.md) - 生成高设计质量的生产级前端界面

#### MCP Servers

- [context7](programming/context7.md) - 实时拉取最新库文档
- [memory](programming/memory.md) - 跨会话持久记忆
- [fetch](programming/fetch.md) - 抓取 URL 内容
- [sequential-thinking](programming/sequential-thinking.md) - 分步骤显式推理

#### Hooks

- [PostToolUse 自动 Lint](programming/auto-lint-hook.md) - 文件修改后自动 lint
- [SessionStart 注入上下文](programming/session-start-hook.md) - 会话开始时读取项目状态

---

### 📝 内容创作

#### Skills & Plugins

- [baoyu-skills](content-creation/baoyu-skills.md) - 翻译、URL 抓取、图像生成、内容发布套件

---

### ⚙️ 产品使用

- [settings.json 配置](product-usage/settings-guide.md) - 核心配置文件说明
- [CLAUDE.md 指令](product-usage/claude-md-guide.md) - 全局行为指令
- [Hooks 配置](product-usage/hooks-guide.md) - 事件触发配置
- [命令行技巧](product-usage/cli-tips.md) - 实用命令
- [MCP 管理](product-usage/mcp-management.md) - MCP Servers 管理

---

## 🚀 快速开始

### 安装 Plugin

```bash
/plugin install superpowers@claude-plugins-official
```

### 添加 MCP Server

```bash
claude mcp add memory npx -y @modelcontextprotocol/server-memory
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```

### 使用配置模板

`templates/` 目录提供可直接复制的配置文件：

```bash
# 查看推荐配置
cat templates/settings.json
cat templates/CLAUDE.md
cat templates/hooks.json
```

---

## 📖 使用说明

1. 浏览 [分类导航](#-分类导航) 找到需要的工具
2. 点击链接查看详细安装和使用方法
3. 参考 `templates/` 目录的配置模板

---

## 🤝 贡献

这是个人自用仓库，所有条目均经过实际使用验证。
