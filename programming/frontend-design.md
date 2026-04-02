# frontend-design

> 生成有设计感的、生产级前端界面，避免千篇一律的"AI 风格"

## 基本信息

- **类型**：Plugin（Skill）
- **安装**：`/plugin install frontend-design@claude-plugins-official`
- **官方仓库**：https://github.com/anthropics/claude-code

## 适用场景

- 构建网页组件、页面、应用、海报
- 创建 Landing Page、Dashboard、React 组件、HTML/CSS 布局
- 美化、重新设计已有 Web UI
- 任何需要高设计质量前端输出的任务

## 核心亮点

- **自动触发**：用户提及 UI、页面、组件、样式美化时自动调用
- **拒绝平庸**：明确禁止使用 Inter/Roboto/系统字体、紫色渐变等 AI 惯用套路
- **设计先行**：在写代码前先确定审美方向（极简/最大化/复古未来/工业风等）
- **完整实现**：输出可直接运行的 HTML/CSS/JS 或 React 代码

## 设计原则

| 维度 | 要求 |
|------|------|
| **字体** | 选有个性的展示字体，避免 Arial/Inter/Roboto |
| **配色** | 强主色 + 锐利点缀色，不用平淡的均匀分布配色 |
| **动效** | CSS 动画或 Motion 库，页面加载时错峰出现最有效 |
| **布局** | 不对称、叠层、对角线流、大量留白或高密度二选一 |
| **背景** | 渐变网格、噪声纹理、几何图案，而非纯色块 |

## 触发方式

安装后 Claude 会在以下情况自动调用：

```
"帮我做一个产品 Landing Page"
"设计一个数据仪表盘"
"美化这个 React 组件"
"写个响应式导航栏"
```

## 安装

```bash
/plugin install frontend-design@claude-plugins-official
```

或手动安装（将 SKILL.md 放入 `~/.claude/skills/frontend-design/`）：

```bash
mkdir -p ~/.claude/skills/frontend-design
# 将 SKILL.md 复制到该目录
```

## 注意事项

- 每次生成的设计风格应该不同，不应收敛到同一套模板
- 最大化风格需要大量动效和特效代码，极简风格需要精确的间距和排版
- 输出代码为生产可用级别，不是原型草图
