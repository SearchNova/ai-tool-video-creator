# AI工具分享视频创作 Skill

适用于 [Claude Code](https://claude.ai/code) 的 Skill，用于自动化创作 AI 工具推荐营销视频。

## 功能

每日搜索一个爆款 AI 工具，自动生成包含配音、字幕、场景动画的 40 秒营销视频，输出为 MP4 格式。

## 视频结构

- **7 场景 12 句** 固定结构
- Hook 痛点共鸣 → 痛点放大 → 产品引入 → 教学演示（安装/使用/功能/MCP）→ 数据背书 → 特点展示 → CTA

## 技术栈

| 组件 | 工具 |
|------|------|
| 视频渲染 | [HyperFrames](https://github.com/opyate/hyperframes) (headless Chrome + Puppeteer) |
| 动画 | GSAP 3.14 Timeline |
| 配音 | Edge TTS (`zh-CN-YunjianNeural`) |
| 音频处理 | ffmpeg (silencedetect, atempo, amix) |
| 运行时 | Node 22 |

## 前置依赖

```bash
# HyperFrames
npm install hyperframes

# Edge TTS
pip install edge-tts

# 系统字体（emoji 渲染必需）
sudo apt-get install -y fonts-noto-color-emoji libnss3 libnspr4 libasound2t64

# ffmpeg（静态二进制文件）
```

## 使用方式

在 Claude Code 中加载此 Skill 后，输入：

> "搜索一个爆款 AI 工具并创作分享视频"

Claude 将自动完成：搜索 → 写文案 → 生成配音 → 渲染视频 → 混音输出。

## 文件说明

```
.claude/skills/ai-tool-video-creator.md   # Skill 定义文件
```

## 许可证

MIT
