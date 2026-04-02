# Hooks 配置指南

Claude Code Hooks 在特定事件发生时执行 shell 命令。

**配置位置**：`~/.claude/settings.json` 的 `hooks` 字段  
**官方文档**：https://docs.anthropic.com/en/docs/claude-code/hooks

## Hook 事件类型

| 事件 | 触发时机 |
|------|---------|
| `SessionStart` | 会话启动时 |
| `PreToolUse` | 调用工具之前 |
| `PostToolUse` | 调用工具之后 |
| `Stop` | 完成回复时 |

## 环境变量

| 变量 | 说明 |
|------|------|
| `$CLAUDE_PROJECT_DIR` | 当前项目根目录 |
| `$CLAUDE_TOOL_NAME` | 触发 hook 的工具名称 |
| `$CLAUDE_TOOL_INPUT_<field>` | 工具输入参数 |
| `$CLAUDE_PLUGIN_ROOT` | 插件根目录 |

## 示例

详见 [编程开发](../programming/README.md) 分类中的 hooks 示例。
