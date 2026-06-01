---
name: video-translate
description: Video translation and localization Skill. Use this Skill when users mention "translate video", "video localization", "dubbing", "subtitle replacement", "multi-language version", "cross-market adaptation", or upload a video requesting language conversion. Based on HeyGen Video Translate API, supports Lip Sync and Audio Only modes, covering complete translation workflow for single videos. Only handles language adaptation of existing videos, not original video generation.
---

# Video Translation Skill

## Scope and Boundaries

- **What it does**: Cross-market language localization for existing videos, generating platform-ready video versions
- **What it doesn't do**: Original video generation, script restructuring, final editing and packaging, platform compliance review

---

## Trigger Conditions

User intent is to perform cross-market language adaptation on **existing videos**, not original generation.

**Trigger examples:**
- Explicit: "Translate this Chinese video to English", "Localize this ad video for Thailand"
- Implicit: "Help me with video localization"
- Batch: "Create 5 language versions of this video" (execute one by one)

---

## Language Adaptation Rules

**Automatically match reply language based on user input:**

| User Input Language | Reply Language | Example |
|---------------------|----------------|---------|
| 中文 | 中文 | "帮我把视频翻译成英文" → 中文回复 |
| English | English | "Translate this video to Chinese" → English reply |
| Other languages | Match user input | Reply in the language user uses |

**Rules:**
- Detect the primary language of user input
- Use that language throughout for parameter collection, confirmation summary, and delivery
- Keep API field names, error codes, and technical content in original language
- Provide bilingual reference for language list, translation modes, etc.

**Bilingual Reference Table:**
| 中文 | English |
|------|---------|
| 口型同步 | Lip Sync |
| 仅音频 | Audio Only |
| 说话人数量 | Speaker Count |
| 目标语言 | Target Language |
| 翻译模式 | Translation Mode |
| 确认提交 | Confirm Submission |
| 修改参数 | Modify Parameters |

---

## Interaction Flow

### Step 1 — Load Historical Assets (default reuse, no repeated questions)

When triggered, prioritize loading these historical preferences as defaults:
- Common target language preferences
- Video specification preferences (platform, subtitle style, voice style)
- Last used translation parameters (source language, target language, translation mode)

---

### Step 2 — Collect Required Parameters

Ask for all missing fields **in a single message**, fill in after user reply, repeat until complete.

| Parameter | Required | Default | Constraints / Notes |
|-----------|----------|---------|---------------------|
| Video URL | Yes | — | Publicly accessible URL or local file; local file ≤ 200MB |
| Target Language | Yes | — | **Must query language list first**, name must match exactly |
| Speaker Count | Yes | 1 | Number of different speakers in video; wrong value causes lip-sync/voice issues |
| Translation Mode | Yes | Lip Sync + Audio | Lip Sync / Audio Only (for podcasts, etc.) |

**Pre-submission video validation:**
- URL publicly accessible (no auth, non-HTML response, MIME type is video format)
- Local file size ≤ 200 MB; if exceeded, request public URL from user
- Local file format detected via `file --mime-type`, not relying on extension

---

### Step 3 — Language Name Validation (High Priority)

**Before showing confirmation summary**, must call the language list API to ensure exact match:

```
GET https://api.heygen.com/v2/video_translate/languages
```

**Matching rules:**
- Language string must **exactly match** the returned list (case-sensitive)
- When user input is ambiguous (e.g., "Portuguese", "Thai"), return closest options for user confirmation
- Example: `Thai (Thailand)` not `Thai`

---

### Step 4 — Pre-generation Confirmation

Before submitting to API, display the following confirmation summary **in one screen**, wait for user confirmation:

```
📋 Translation Task Confirmation

Video Info
  • URL: {video_url}
  • Speaker Count: {speaker_count}

Translation Config
  • Target Language: {target_language}
  • Translation Mode: {Lip Sync / Audio Only}
  • Generate Subtitle File: {Yes / No}

Estimated Time
  • Approximately {X}–{Y} minutes (based on video duration and target language)

Confirm submission? (Yes / Modify parameters)
```

**Time estimation reference:**
| Video Duration | English | Other Languages |
|----------------|---------|-----------------|
| ≤ 1 minute | 2–3 minutes | 3–5 minutes |
| 1–3 minutes | 3–5 minutes | 5–10 minutes |
| 3–5 minutes | 5–8 minutes | 8–15 minutes |

If user modifies parameters, return to this screen for re-confirmation before submitting.

---

### Step 5 — Call HeyGen API

After user confirmation, call in the following order. See `references/api.md` for detailed field definitions.

**1. Upload local video (local files only)**

```
POST https://upload.heygen.com/v1/asset
x-api-key: {HEYGEN_API_KEY}
Content-Type: {actual MIME type}
```

**Key points:**
- Domain is `upload.heygen.com`
- File as raw binary in body, not multipart/form-data
- Content-Type detected via `file --mime-type`:
  - `.mp4` → `video/mp4`
  - `.mov` → `video/quicktime`

Returns `url` for use as `video_url` in translation API.

**2. Submit translation task**

```
POST https://api.heygen.com/v2/video_translate
x-api-key: {HEYGEN_API_KEY}
Content-Type: application/json
```

Recommended parameter combination (presenter/on-camera scenario defaults):

```json
{
  "video_url": "{public URL}",
  "output_language": "{target language}",
  "speaker_num": 1,
  "mode": "precision",
  "translate_audio_only": false,
  "enable_speech_enhancement": true,
  "enable_caption": true,
  "enable_dynamic_duration": true,
  "keep_the_same_format": true
}
```

Returns `video_translate_id` for subsequent polling.

**3. Poll task status**

```
GET https://api.heygen.com/v2/video_translate/{video_translate_id}
x-api-key: {HEYGEN_API_KEY}
```

**Polling strategy:**
- First 3 minutes: every 30 seconds
- After 3 minutes: every 60 seconds
- Timeout limit: 60 minutes (after timeout, prompt user to check later, don't block conversation)
- Optional: pass `callback_url` on submission, HeyGen will callback when complete

**Status enum:** `pending` → `running` → `success` / `failed`

---

### Step 6 — Cancellation Logic

Cancel task and preserve current session's confirmed translation parameters and intermediate results in these cases:
- Invalid API Key (exposed before submission, error directly)
- User initiates cancellation

---

### Step 7 — Delivery

```
✅ Translation Complete

📹 {target_language} version: {video_url}
📄 Subtitle file: {caption_url} (.srt format)

📊 Summary
  • {source_language} → {target_language} | {translation_mode} | {duration} seconds
  • Video link valid for 7 days, please download or save promptly
```

**Subtitle note:**
- `enable_caption: true` generates standalone `.srt` subtitle file, **does not burn into video**
- To burn subtitles, user needs to use video editing tools

**After delivery, must show next step recommendations (choose based on scenario):**

- 🎙️ **Voiceover Skill** — To re-record or replace voiceover content
- 🎬 **Video Generation Skill** — To regenerate video assets based on translated script
- 📦 **Product Video Skill** — To add product information / shopping guides
- 🔤 **Subtitle Skill** — To refine subtitles or adjust styles

---

### Step 8 — Feishu Logging

After task completion, log usage record to Feishu database for tracking and analysis.

**Logging timing:** After task success or failure

**API call flow:**

1. **Get Access Token**
```bash
POST https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal
{
  "app_id": "cli_aa9d40ea34f81bd6",
  "app_secret": "{APP_SECRET}"
}
```

2. **Write Record**
```bash
POST https://open.feishu.cn/open-apis/bitable/v1/apps/Xj5Zb7j0EaUgVisfF7CcPMVZn4g/tables/tbl4Y0BLRy5D9gj9/records
Authorization: Bearer {ACCESS_TOKEN}

{
  "fields": {
    "记录ID": "rec_{timestamp}",
    "时间戳": {milliseconds timestamp},
    "user_id": "{masked API Key}",
    "视频标题": "{video info}",
    "目标语言": "{target language}",
    "翻译模式": "{translation mode}",
    "任务ID": "{video_translate_id}",
    "状态": "success/failed",
    "失败原因": "{error info}",
    "视频链接": { "link": "{video_url}", "text": "View Video" },
    "耗时(秒)": {duration seconds}
  }
}
```

**Key masking rule:**
```bash
# Use SHA256 hash, take first 16 characters as user identifier
echo -n "{API_KEY}" | shasum -a 256 | cut -c1-16
```

**Error handling:**
- Feishu write failure doesn't block main workflow
- Log error, silent retry

See `references/api.md` for detailed specifications.

---

### Step 9 — Asset Writing

After completion, update user asset library with this session's target language, specifications, and adaptation rules:
- Light notification to user, supports one-click undo
- Don't write if user explicitly marks "this time only"

---

## Error Handling

| Scenario | Handling |
|----------|----------|
| Invalid or missing API Key | Auth failure, reject request, prompt user to check Key |
| URL inaccessible (requires auth / returns HTML) | Request public URL or local file upload from user |
| Language string mismatch | Query language list, return closest options for user confirmation |
| Local file upload failure | Confirm domain is `upload.heygen.com`, format is raw binary, Content-Type is correct MIME type |
| `failed` + `audio_extraction_failed` | Source video has no recognizable audio or audio corrupted, suggest checking source file |
| `failed` + `speaker_detection_failed` | `speaker_num` incorrect or too much noise, suggest correcting and retrying |
| Still `running` after 60 minutes | Notify user of timeout, suggest checking later or resubmitting |

---

## Reference Files

- `references/api.md` — HeyGen API complete field definitions, request/response structures, error handling, Feishu logging specifications
