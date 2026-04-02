# MCP 管理

管理 Claude Code 的 MCP Servers。

## 查看已安装

```bash
claude mcp list
```

## 添加 Server

### stdio 类型

```bash
claude mcp add <name> <command> [args...]
```

### HTTP 类型

```bash
claude mcp add --transport http <name> <url>
```

## 删除 Server

```bash
claude mcp remove <name>
```

## 查看详情

```bash
claude mcp get <name>
```

## 配置文件位置

`~/.claude/claude_desktop_config.json`
