# settings.json 配置指南

Claude Code 核心配置文件，位于 `~/.claude/settings.json`（全局）或 `.claude/settings.json`（项目级）。

## 推荐配置

```json
{
  "alwaysThinkingEnabled": true,
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true
  }
}
```

## 常用配置项

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `alwaysThinkingEnabled` | boolean | 始终开启 extended thinking |
| `enabledPlugins` | object | 已启用的插件列表 |
| `env` | object | 注入环境变量 |
| `hooks` | object | hooks 配置 |

## 代理配置

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://your-proxy.example.com",
    "ANTHROPIC_AUTH_TOKEN": "your-token-here"
  }
}
```

⚠️ 不要将含真实 token 的配置提交到公开仓库
