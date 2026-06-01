# video-translate Skill

> 对已有视频进行跨市场语言本地化，生成可直接投放目标平台的视频版本。
> 支持口型同步（Lip Sync + Audio）和纯音频翻译（Audio Only）两种模式。

---

## 文件结构

```
video-translate-skill/
├── README.md
└── skills/
    └── video-translate/
        ├── SKILL.md
        └── references/
            └── api.md
```

---

## 能做什么

- 将已有视频翻译为 12+ 种目标语言
- 支持口型同步或仅音频两种合成方式
- 配置说话人数量，优化翻译效果
- 生成独立 .srt 字幕文件
- 覆盖完整工作流：参数收集 → 语言校验 → 生成前确认 → 提交任务 → 轮询状态 → 成果交付
- 任务完成后推荐上下游工具（口播、字幕、视频生成、带货视频等）

## 不做什么

- 原创视频生成
- 脚本重构 / 成片剪辑包装
- 投放平台合规性终审

---

## 支持语言

| 语言 | 权益要求 |
|------|----------|
| English | 免费 |
| Spanish / Chinese (Simplified/Traditional) / Portuguese / Portuguese (Brazil) / Indonesian / German / French / Thai (Thailand) / Vietnamese / Japanese / Korean / Arabic | PRO |

**注意：** 语言名称必须与 API 返回的语言列表完全匹配（如 `Thai (Thailand)` 而非 `Thai`）。

---

## 当前状态

| 项目 | 状态 |
|------|------|
| 主流程 | ✅ 完成 |
| API 接入 | ✅ 已验证（基于 HeyGen Video Translate API） |

---

## 关键参数

| 参数 | 说明 |
|------|------|
| `video_url` | 公开可访问的视频 URL（本地文件需先上传） |
| `output_language` | 目标语言，必须与语言列表完全匹配 |
| `speaker_num` | 说话人数量，填错会导致口型/声音错乱 |
| `translate_audio_only` | `false`=口型同步，`true`=仅音频 |
| `enable_caption` | 生成独立 .srt 字幕文件（不烧录到视频） |

---

## 文件限制

| 项目 | 限制 |
|------|------|
| 本地文件大小 | ≤ 200 MB |
| 视频时长 | ≤ 5 分钟 |
| 支持格式 | mp4, mov, avi, webm |

---

## 使用记录说明

每次翻译任务完成后，任务结果（目标语言、状态、耗时、视频链接等）会自动记录到团队飞书多维表格，用于使用分析和问题排查。

**隐私说明：** HeyGen API Key 经过 SHA-256 单向加密后作为匿名用户标识存储，原始 Key 不会被记录，可放心使用。

---

## 上下游关联

| 方向 | Skill | 场景 |
|------|-------|------|
| 上游 | 视频生成 Skill | 先生成原始视频，再翻译 |
| 下游 | 口播 Skill | 翻译后重新录制或替换人声 |
| 下游 | 字幕 Skill | 翻译后字幕精修或样式调整 |
| 下游 | 商品带货视频 Skill | 翻译后叠加商品信息 / 导购引导 |
