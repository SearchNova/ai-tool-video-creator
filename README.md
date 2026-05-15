# AI工具分享视频创作 Skill

适用于 [Claude Code](https://claude.ai/code) 的 Skill，用于自动化创作 AI 工具推荐营销视频。

## 演示效果

<video src="https://github.com/SearchNova/ai-tool-video-creator/releases/download/demo/firecrawl_final_v5.mp4" controls muted width="100%"></video>

以 Firecrawl 为例的 40 秒营销视频成品

## 功能

每日搜索一个爆款 AI 工具，自动生成包含配音、字幕、场景动画的营销视频，输出为 MP4 格式。

## 视频结构

7 场景 12 句固定结构：

| 场景 | 句数 | 内容 |
|------|------|------|
| Hook | 2 | 痛点共鸣，引发好奇 |
| 痛点放大 | 2 | 具体使用场景 |
| 产品引入 | 1 | 工具名称+定位 |
| 教学演示 | 4 | 安装/使用/功能/MCP |
| 数据背书 | 1 | 用户数+效果数据 |
| 特点展示 | 1 | 关键性能指标 |
| CTA | 1 | 温和引导 |

## 使用方式

在 Claude Code 中加载此 Skill 后，输入：

> "搜索一个爆款 AI 工具并创作分享视频"

Claude 将自动完成：搜索工具 → 创作文案 → 生成配音 → 渲染视频 → 混音输出。

## 技术栈

- **视频渲染**: HyperFrames (headless Chrome + Puppeteer)
- **动画**: GSAP Timeline
- **配音**: Edge TTS
- **音频处理**: ffmpeg

## 文件说明

```
.claude/skills/ai-tool-video-creator.md   # Skill 定义文件
firecrawl_final_v5.mp4                    # 演示视频（Firecrawl 案例）
```

## 许可证

MIT
