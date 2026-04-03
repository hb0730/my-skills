# baoyu-skills

> 宝玉（Jim Liu）分享的内容创作 Skill 套件，覆盖翻译、抓取、图像生成、发布等日常工作流

## 基本信息

- **类型**：Plugin（多个 Skill）
- **安装**：`/plugin install baoyu-skills@baoyu-skills`
- **官方仓库**：https://github.com/JimLiu/baoyu-skills
- **依赖**：需要安装 `bun` 或 `npx`

## 包含的 Skills

### 翻译 & 文本处理

| Skill | 功能 |
|-------|------|
| `baoyu-translate` | 三模式翻译：快速 / 普通 / 精细（支持自定义词汇表） |
| `baoyu-format-markdown` | Markdown 格式规范化 |
| `baoyu-markdown-to-html` | Markdown 转 HTML |

### 内容抓取

| Skill | 功能 |
|-------|------|
| `baoyu-url-to-markdown` | 抓取任意 URL 转为 Markdown（Chrome CDP，支持 JS 渲染） |
| `baoyu-youtube-transcript` | 提取 YouTube 字幕 |
| `baoyu-danger-x-to-markdown` | 抓取 X/Twitter 内容转 Markdown |

### 图像生成

| Skill | 功能 |
|-------|------|
| `baoyu-imagine` | AI 图像生成 |
| `baoyu-infographic` | 信息图生成 |
| `baoyu-article-illustrator` | 文章自动配图 |
| `baoyu-cover-image` | 封面图生成 |
| `baoyu-comic` | 漫画生成 |
| `baoyu-xhs-images` | 小红书风格图片 |
| `baoyu-compress-image` | 图片压缩 |

### 幻灯片

| Skill | 功能 |
|-------|------|
| `baoyu-slide-deck` | 生成幻灯片 |

### 内容发布

| Skill | 功能 |
|-------|------|
| `baoyu-post-to-weibo` | 发布到微博 |
| `baoyu-post-to-wechat` | 发布到微信 |
| `baoyu-post-to-x` | 发布到 X/Twitter |

## 安装

### 第一步：添加 Marketplace

在 `~/.claude/settings.json` 中添加：

```json
{
  "extraKnownMarketplaces": {
    "baoyu-skills": {
      "source": {
        "source": "github",
        "repo": "JimLiu/baoyu-skills"
      }
    }
  }
}
```

### 第二步：安装 Plugin

```
/plugin install baoyu-skills@baoyu-skills
```

## 常用触发示例

```
"翻译这篇文章"
"精翻这段英文"
"把这个 URL 保存为 Markdown"
"提取这个 YouTube 视频的字幕"
"生成一张封面图"
"发布到微博"
```

## 配置（EXTEND.md）

部分 Skill 支持通过 `EXTEND.md` 自定义行为（首次运行时会引导配置）：

- **baoyu-translate**：默认目标语言、翻译模式、受众、自定义词汇表
- **baoyu-url-to-markdown**：媒体下载策略、默认输出目录

配置文件位置（按优先级）：

```
.baoyu-skills/<skill-name>/EXTEND.md     # 项目级
~/.baoyu-skills/<skill-name>/EXTEND.md   # 用户级
```

## 注意事项

- 需要安装 `bun`（推荐）或 `npx` 才能运行脚本
- `danger-` 前缀的 Skill 会执行有副作用的操作（如发布、抓取登录页），使用前确认
- 首次使用会通过交互问卷引导配置偏好
