# fm

[fm.zoomquiet.io](https://fm.zoomquiet.io) — 本地生成电台。Cloudflare Pages 静态站点，`public/` 即站点根目录。

首页 `public/index.html` 是本 README 的规格化版本：只做作品索引与站点说明。每个作品放在 `public/<YYMMDD>/` 日期路径下作为永久链接，后续新作品上线不影响旧链接。

## 作品

| 路径 | 作品 | 说明 |
|---|---|---|
| [`/261222/`](https://fm.zoomquiet.io/261222/) | 《未曾问我》take 2 | `zhnv#41 v2 §8` 中文歌词，`mlx-community/MiniMax-Music3-8bit` 在 M1 Max 上全本地生成；页面含歌词、创作过程、实验详情（选型 / 量化对比 / 实测数据 / 质检）、#DeClaude 声明 |
| [`/anna-archive-die-young/`](https://fm.zoomquiet.io/anna-archive-die-young/) | 《安娜之殇》 | 据 @Curingieul 2026-12-19 推文事实写成的五言歌词（洪武正韵十七阳韵）；18 轮迭代，Suno v6.1 Pro 生成两版定稿：中文 `d66e55a2`、英俄法三语 `39688892`；页面含两首歌、歌词、听辨验收、版本沿革与创作过程；全过程记录见 [ZoomQuiet/fm#2](https://github.com/ZoomQuiet/fm/issues/2) |

## 目录

```text
public/
├── index.html                        首页：作品索引 + 站点说明（本 README 的规格化）
├── 261222/                           作品页（日期路径，永久链接）
│   ├── index.html                    单页（内联 CSS/JS，无外部依赖）
│   └── audio/
│       ├── weicengwenwo-take2.opus   主音频，Opus 128 kbps VBR（2.3 MB）
│       └── weicengwenwo-take2.m4a    AAC 160 kbps 兜底（Safari / iOS 微信）
├── anna-archive-die-young/           《安娜之殇》作品页（命名路径，永久链接）
│   ├── index.html                    单页（内联 CSS/JS，无外部依赖）
│   └── audio/
│       ├── anna-cn.opus              中文版 d66e55a2，Opus 128 kbps VBR
│       ├── anna-cn.m4a               AAC 160 kbps 兜底
│       ├── anna-trilang.opus         三语版 39688892，Opus 128 kbps VBR
│       └── anna-trilang.m4a          AAC 160 kbps 兜底
├── robots.txt                        #DeClaude L0：禁止 ClaudeBot / Claude-User / Claude-SearchBot / __usage_ai-training
└── _headers                          Content-Signal: ai-train=no, search=yes, ai-input=no
```

## 新增作品

1. 在 `public/<YYMMDD>/` 下放该作品的 `index.html` 与 `audio/`，音频引用用相对路径（如 `audio/xxx.opus`），页面顶部加回首页的链接 `<a href="/">`。
2. 在首页“作品索引”加一张卡片，链接到 `/<YYMMDD>/`。
3. 已发布作品的路径不再改动。

## 重新生成音频

```bash
SRC="/Users/zoomq/Music/SUNO/未曾问我_zhnv41_NDH-8bit_take2_seed142.wav"
ffmpeg -i "$SRC" -c:a libopus -b:a 128k -vbr on -application audio -ar 48000 -ac 2 \
  public/261222/audio/weicengwenwo-take2.opus
ffmpeg -i "$SRC" -c:a aac -b:a 160k -ar 44100 -ac 2 -movflags +faststart \
  public/261222/audio/weicengwenwo-take2.m4a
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
