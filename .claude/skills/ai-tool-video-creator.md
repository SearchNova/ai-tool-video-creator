# AI工具分享视频创作

当用户要求"搜索一个爆款AI工具并创作分享视频"或类似指令时，启动此工作流。

## 1. 搜索爆款AI工具（多源）

### 来源A：联网搜索
使用 WebSearch 搜索近期热门AI工具：
- 搜索词建议：`2026年5月 最新AI工具`, `AI工具推荐`, `爆款AI工具`, `AI工具测评`

### 来源B：GitHub热门榜
使用以下方式获取高星/热门开源项目：
```bash
# 查看GitHub Trending（今日热门）
gh api repos/trending 2>/dev/null || curl -s https://github.com/trending | grep -oP 'href="/\K[^"]+' | head -20

# 搜索高星AI相关项目（过去一周）
gh search repos --sort stars --order desc --limit 10 "AI tool" language:Python stars:>1000 pushed:>2026-05-08

# 或者直接访问 trending 页面获取信息
# https://github.com/trending
```

**选择标准**：有实际应用场景、解决明确痛点、能提升工作效率或应用范围广、受益人群高的AI工具或开源项目（不限于内容创作类）
**记录**：工具/项目名称、核心功能、目标用户、解决的痛点、官方数据/Star数

## 2. 创作12句配音文案

严格按以下结构创作，每句对应一个语音段落：

| # | 模块 | 内容要求 |
|---|------|---------|
| 1-2 | Hook | 痛点共鸣，引发好奇 |
| 3-4 | 痛点放大 | 2个具体使用场景（不要3个，保持简洁） |
| 5 | 产品引入 | 工具名称+定位 |
| 6-9 | 教学演示 | 安装步骤、使用方法、核心功能、生态集成 |
| 10 | 数据背书 | 用户数+效果数据（如无可合理估算） |
| 11 | 特点展示 | 关键性能指标 |
| 12 | CTA | 温和引导，无强营销感 |

**文案约束**：
- 每句末尾不加句号（问号保留）
- 不出现emoji
- CTA不能出现"前100名送""限时抢购"等强转化文案
- 保持"优质分享"调性
- 教学部分要细致：展示安装命令、使用代码、GitHub README中的演示案例

## 3. 创建HTML视频项目

项目目录：`/tmp/[tool-name]-video/`

复制参考模板 `/tmp/huotoo-video/index.html`，修改所有文案内容。

**场景结构（7场景12句）**：
1. Hook（sub1+sub2）
2. 痛点（sub3+sub4）— 2个痛点，保持简洁
3. 产品引入（sub5）
4. 教学演示（sub6+sub7+sub8+sub9）— 安装+使用+功能+MCP集成
5. 数据背书（sub10）
6. 特点展示（sub11）
7. CTA（sub12）

**教学场景HTML结构示例**：
```html
<div class="demo-scene" id="demo1">
  <div class="demo-container">
    <div class="demo-label">Step 1: 安装</div>
    <div class="code-block">
      <span class="cmd">pip install</span> firecrawl-py
    </div>
    <div class="demo-desc">一行命令，<span class="highlight">秒速安装</span></div>
  </div>
</div>
```

**关键技术约束**：
- 画布尺寸：1920x1080，视频时长根据配音实际时长调整
- GSAP timeline 中 `window.__hf = { duration: 40, seek: (t) => tl.seek(t) };`
- 字幕样式：`.subtitle-text` 使用轻量 `text-shadow`，设置 `background: transparent !important`
- emoji必须确保系统已安装 `fonts-noto-color-emoji`（否则headless Chrome渲染为方框）
- 7个场景的时间轴必须与12段语音精确对齐

## 4. 生成配音

```bash
# 将12句文案写入 voice.txt
cat > /tmp/voice.txt << 'EOF'
[12句文案]
EOF

# 生成自然速度配音（大佬音色）
edge-tts --voice zh-CN-YunjianNeural --file /tmp/voice.txt --write-media /tmp/voice_raw.mp3

# 计算时长，用atempo加速到目标时长（不超过1.25x）
ffmpeg -i /tmp/voice_raw.mp3 -filter_complex "atempo=1.20" -ar 24000 -ac 1 /tmp/voice_35s.mp3 -y

# 精确silencedetect分析语音段落（d=0.25, noise=-50dB）
ffmpeg -i /tmp/voice_35s.mp3 -af silencedetect=noise=-50dB:d=0.25 -f null -
```

**silencedetect解析规则**：
- 检测所有静音段，提取语音段（非静音段）
- 持续时间 < 0.35s 的静音段视为句子内部停顿，合并到相邻语音段
- 最终得到精确的12个语音段起止时间

## 5. 同步字幕与场景时间

根据silencedetect结果更新HTML：
- 12个 `subtitle-text` div 的显示起止时间
- 7个场景的 GSAP timeline 起止时间

**对齐原则（秒级精确）**：
- 场景N的 `opacity:1` 时间 = 该场景第一句语音开始时间
- 场景N的 `opacity:0` 时间 = 该场景最后一句语音结束时间 + 0.2s
- 字幕 `opacity:1` 时间 = 对应语音段开始时间
- 字幕 `opacity:0` 时间 = 对应语音段结束时间 + 0.2s

## 6. 渲染视频

```bash
cd /tmp/[tool-name]-video
/tmp/node22-bin/bin/node node_modules/.bin/hyperframes render --fps 30 --output renders/final.mp4
```

必须使用 Node 22，Node 18会因 `styleText` 导入错误失败。

**emoji渲染前提**：确保系统已安装emoji字体：
```bash
sudo apt-get install -y fonts-noto-color-emoji
fc-list | grep -i emoji  # 验证安装
```

## 7. 混音输出

```bash
# 配音 + 背景音乐混合（配音音量150%，背景音乐音量12%）
ffmpeg -i /tmp/voice_35s.mp3 -i /tmp/tech_bg_music_v2.mp3 -filter_complex \
  "[0:a]volume=1.5[a1];[1:a]aloop=loop=-1:size=0[aloop];[aloop]atrim=0:40,asetpts=PTS-STARTPTS[amusic];[amusic]volume=0.12[a2];[a1][a2]amix=inputs=2:duration=longest[aout]" \
  -map "[aout]" -t 40 -ac 2 -ar 44100 /tmp/mixed.mp3 -y

# 合并视频和音频
ffmpeg -i renders/final.mp4 -i /tmp/mixed.mp3 -c:v copy -c:a aac -b:a 192k -shortest \
  /mnt/d/videos/[tool-name]_final.mp4 -y
```

## 8. 生成作品描述

每个视频完成后，同时生成作品描述文件 `/tmp/[tool-name]-video/作品描述.md`：

```markdown
# [工具名] 视频作品描述

## 作品标题
[吸引点击的标题，突出痛点+解决方案]

## 作品介绍
[3-5段，详细介绍工具功能、使用场景、核心优势]

## 话题
#[工具名] #AI工具 #效率工具 [其他相关标签]
```

## 验证 checklist

- [ ] 字幕无黑底
- [ ] emoji正确渲染（已安装fonts-noto-color-emoji）
- [ ] 配音语速自然（不超过1.25x）
- [ ] 字幕与配音时间精确同步（秒级）
- [ ] 场景切换与配音内容一致
- [ ] 教学场景展示安装/使用/功能/MCP集成
- [ ] 背景音乐不盖过人声
- [ ] CTA无强营销感
- [ ] 输出文件在 `/mnt/d/videos/`
