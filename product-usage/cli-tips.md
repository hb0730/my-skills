# 命令行技巧

Claude Code 实用命令和快捷方式。

## 直接运行命令

在输入框中使用 `!` 前缀：

```
! git status
! cat src/main.py
! npm test
```

输出会进入对话，Claude 可以直接分析。

## 常用命令

### /compact

压缩对话历史，降低 token 消耗：

```
/compact
```

### /model

切换模型：

```
/model claude-opus-4-6      # 最强推理
/model claude-sonnet-4-6    # 平衡（默认）
/model claude-haiku-4-5     # 最快
```

### /fast

快速输出模式：

```
/fast
```
