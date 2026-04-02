# superpowers

> 完整的 AI 辅助软件开发工作流，从需求到上线的全流程 skill 套件

## 基本信息

- **类型**：Plugin
- **安装**：`/plugin install superpowers@claude-plugins-official`
- **官方仓库**：https://github.com/obra/superpowers

## 适用场景

所有软件开发项目，尤其是需要 Claude 高质量、不偏轨地完成复杂任务时。

## 核心亮点

- **自动触发**：不需要手动 `/skill`，Claude 识别到对应场景会自动调用
- **14 个 skill** 覆盖完整开发流程
- **强制规范**：brainstorming→writing-plans→TDD→verification 环环相扣
- **防止 AI 自嗨**：大幅减少"直接乱写代码"的问题

## 包含的 Skills

| Skill | 触发时机 | 作用 |
|-------|---------|------|
| `brainstorming` | 任何创意/功能实现前 | 需求澄清→方案设计→写 spec |
| `writing-plans` | spec 完成后 | 生成逐步实施计划 |
| `test-driven-development` | 实现任何功能/修复前 | 强制 red→green→refactor 循环 |
| `systematic-debugging` | 遇到 bug/测试失败时 | 系统化找根因，禁止瞎猜 |
| `requesting-code-review` | 实现完成后 | 代码审查请求 |
| `receiving-code-review` | 收到 review 反馈时 | 不盲目接受，技术验证后再改 |
| `verification-before-completion` | 声称完成之前 | 强制运行验证命令 |
| `using-git-worktrees` | 开始隔离功能开发时 | 创建独立 worktree |
| `finishing-a-development-branch` | 实现完成、准备合并时 | 引导完成 merge/PR/清理 |
| `dispatching-parallel-agents` | 有 2+ 个独立任务时 | 并行派发子 agent |
| `subagent-driven-development` | 执行实施计划时 | 子 agent 逐任务执行 |
| `executing-plans` | 在当前会话执行计划时 | inline 顺序执行计划 |
| `writing-skills` | 创建/编辑 skill 时 | skill 编写规范 |
| `using-superpowers` | 每次会话开始 | 建立 skill 使用规则 |

## 安装后配置

安装后会自动通过 SessionStart hook 注入上下文，无需额外配置。

推荐在 `~/.claude/settings.json` 中确认：

```json
{
  "alwaysThinkingEnabled": true,
  "enabledPlugins": {
    "superpowers@claude-plugins-official": true
  }
}
```

## 使用效果

- 需求阶段：Claude 会先问清楚需求，而非直接写代码
- 实现阶段：强制先写测试，再写实现
- 完成阶段：必须跑通验证命令才能声称"完成"
- 整体质量：显著减少返工和 bug
