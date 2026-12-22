# fm

[fm.zoomquiet.io](https://fm.zoomquiet.io) — 本地生成电台。Cloudflare Pages 静态单页，`public/` 即站点根目录。

## 当前内容

- 《未曾问我》take 2 — `zhnv#41 v2 §8` 中文歌词，`mlx-community/MiniMax-Music3-8bit` 在 M1 Max 上全本地生成
- 页面：歌词、创作过程、实验详情（选型 / 量化对比 / 实测数据 / 质检）、#DeClaude 声明

## 目录

```text
public/
├── index.html                        单页（内联 CSS/JS，无外部依赖）
├── robots.txt                        #DeClaude L0：禁止 ClaudeBot / Claude-User / Claude-SearchBot / __usage_ai-training
├── _headers                          Content-Signal: ai-train=no, search=yes, ai-input=no
└── audio/
    ├── weicengwenwo-take2.opus       主音频，Opus 128 kbps VBR（2.3 MB）
    └── weicengwenwo-take2.m4a        AAC 160 kbps 兜底（Safari / iOS 微信）
```

## 重新生成音频

```bash
SRC="/Users/zoomq/Music/SUNO/未曾问我_zhnv41_NDH-8bit_take2_seed142.wav"
ffmpeg -i "$SRC" -c:a libopus -b:a 128k -vbr on -application audio -ar 48000 -ac 2 \
  public/audio/weicengwenwo-take2.opus
ffmpeg -i "$SRC" -c:a aac -b:a 160k -ar 44100 -ac 2 -movflags +faststart \
  public/audio/weicengwenwo-take2.m4a
```

## 发布

```bash
source ~/.config/fm/.env     # CLOUDFLARE_API_TOKEN + CLOUDFLARE_ACCOUNT_ID

# 首次：创建项目与绑定域名（已完成）
cf pages create --name fm --production-branch main
cf pages domains create fm --name fm.zoomquiet.io

# 上传静态资源（cf v1.3.0 的 `cf pages deploy` 已禁用 Legacy Pages，会报错并提示用 wrangler）
npx --yes wrangler@4 pages deploy public --project-name fm --branch main --commit-dirty=true
```

- Pages 项目：`fm` → `fm-ao3.pages.dev`
- 自定义域名：`fm.zoomquiet.io`（CNAME → `fm-ao3.pages.dev`，proxied）
- 源 WAV 与质检数据：`/Users/zoomq/Music/SUNO/zhnv41-zh-v2/`
