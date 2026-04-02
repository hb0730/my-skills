# SessionStart 注入项目上下文

> 每次会话开始时自动读取项目状态，让 Claude 第一时间了解当前情况

## 配置方式

编辑 `~/.claude/settings.json`，添加：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "cd \"$CLAUDE_PROJECT_DIR\" && echo '{\"hookSpecificOutput\": {\"hookEventName\": \"SessionStart\", \"additionalContext\": \"Current branch: '$(git branch --show-current 2>/dev/null || echo unknown)'. Last commit: '$(git log -1 --oneline 2>/dev/null || echo none)'.\"}}'",
            "async": false
          }
        ]
      }
    ]
  }
}
```

## 配置说明

- `async: false`：同步执行，确保上下文在 Claude 第一次回复前注入
- `hookSpecificOutput.additionalContext`：向 Claude 注入上下文的标准格式
- 自动读取当前分支和最后一次提交

## 使用效果

每次新会话开始，Claude 会自动知道当前在哪个分支、最后一次提交是什么，无需手动告知。
