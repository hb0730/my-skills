# PostToolUse 自动 Lint

> 每次 Claude 修改文件后自动触发 lint，防止引入格式问题

## 配置方式

编辑 `~/.claude/settings.json`，添加：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": "cd \"$CLAUDE_PROJECT_DIR\" && npx eslint --fix \"$CLAUDE_TOOL_INPUT_file_path\" 2>/dev/null || true",
            "async": true
          }
        ]
      }
    ]
  }
}
```

## 配置说明

- `matcher`：匹配 `Edit|Write|MultiEdit` 工具，覆盖所有文件修改操作
- `async: true`：异步执行，不阻塞 Claude
- `$CLAUDE_TOOL_INPUT_file_path`：被修改文件的路径

## 其他 Linter 示例

### Python (ruff)

```bash
ruff check --fix "$CLAUDE_TOOL_INPUT_file_path"
```

### Go (gofmt)

```bash
gofmt -w "$CLAUDE_TOOL_INPUT_file_path"
```

### Rust (rustfmt)

```bash
rustfmt "$CLAUDE_TOOL_INPUT_file_path"
```

## 使用效果

配置后，Claude 每次修改代码文件，lint 工具会自动运行并修复格式问题。
