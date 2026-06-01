# Video Translation API Specification

> **Current Status: Verified based on actual API calls**
> The following field definitions have been verified through actual HeyGen API usage.

---

## Authentication

All requests require the following headers:

```
x-api-key: {HEYGEN_API_KEY}
Content-Type: application/json
```

---

## API 1: Query Supported Languages

**Must call this API before submitting translation** to ensure language name matches exactly.

### Request

```
GET https://api.heygen.com/v2/video_translate/languages
x-api-key: {HEYGEN_API_KEY}
```

### Response

```json
{
  "languages": [
    "English",
    "Spanish",
    "Chinese (Simplified)",
    "Chinese (Traditional)",
    "Portuguese",
    "Portuguese (Brazil)",
    "Indonesian",
    "German",
    "French",
    "Thai (Thailand)",
    "Vietnamese",
    "Japanese",
    "Korean",
    "Arabic"
  ]
}
```

**Note:** Language strings must **exactly match** the list (case-sensitive), e.g., `Thai (Thailand)` not `Thai`.

---

## API 2: Upload Local Video

Local files must be uploaded first to get a URL, then call the translation API.

### Request

```
POST https://upload.heygen.com/v1/asset
x-api-key: {HEYGEN_API_KEY}
Content-Type: {actual MIME type}
```

**Key points:**
- Domain is `upload.heygen.com` (not `api.heygen.com`)
- File as **raw binary** directly in body, **not** multipart/form-data
- Content-Type must be **actual MIME type**, detected via `file --mime-type` or magic bytes
  - `.mp4` → `video/mp4`
  - `.mov` → `video/quicktime`
  - `.avi` → `video/x-msvideo`

### Response

```json
{
  "url": "https://cdn.heygen.com/uploaded/xxx.mp4"
}
```

The returned `url` can be used directly as the `video_url` parameter for the translation API.

---

## API 3: Submit Translation Task

### Request

```
POST https://api.heygen.com/v2/video_translate
x-api-key: {HEYGEN_API_KEY}
Content-Type: application/json
```

### Body Parameters

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `video_url` | Yes | — | **String type**, publicly accessible video URL |
| `output_language` | Yes | — | Target language, must exactly match language list |
| `speaker_num` | Yes | 1 | Number of speakers in video, wrong value causes lip-sync/voice issues |
| `title` | No | — | Task title |
| `mode` | No | `"precision"` | Translation precision: `"precision"` / `"fast"` |
| `translate_audio_only` | No | `false` | `true`=Audio Only translation, `false`=Lip Sync |
| `enable_speech_enhancement` | No | `true` | Speech enhancement |
| `enable_caption` | No | `false` | **Generate standalone .srt subtitle file**, not burned into video |
| `enable_dynamic_duration` | No | `true` | Dynamically adjust duration to match translation |
| `keep_the_same_format` | No | `true` | Keep original video format |
| `callback_url` | No | — | Callback URL when task completes |

### Recommended Parameter Combinations

**Presenter/On-camera scenario:**
```json
{
  "video_url": "https://example.com/video.mp4",
  "output_language": "English",
  "speaker_num": 1,
  "mode": "precision",
  "translate_audio_only": false,
  "enable_speech_enhancement": true,
  "enable_caption": true,
  "enable_dynamic_duration": true,
  "keep_the_same_format": true
}
```

**Podcast/No lip-sync needed scenario:**
```json
{
  "video_url": "https://example.com/podcast.mp4",
  "output_language": "English",
  "speaker_num": 1,
  "mode": "fast",
  "translate_audio_only": true,
  "enable_caption": true
}
```

### Response

```json
{
  "video_translate_id": "trans_abc123xyz"
}
```

Returns `video_translate_id` for subsequent polling.

---

## API 4: Query Task Status

### Request

```
GET https://api.heygen.com/v2/video_translate/{video_translate_id}
x-api-key: {HEYGEN_API_KEY}
```

### Response (Processing)

```json
{
  "status": "pending"
}
```

or

```json
{
  "status": "running"
}
```

### Response (Success)

```json
{
  "status": "success",
  "url": "https://cdn.heygen.com/outputs/trans_abc123xyz.mp4",
  "caption_url": "https://cdn.heygen.com/outputs/trans_abc123xyz.srt",
  "duration": 62
}
```

| Field | Description |
|-------|-------------|
| `status` | `pending` / `running` / `success` / `failed` |
| `url` | Translated video download URL |
| `caption_url` | Subtitle file download URL (.srt format), only returned when `enable_caption: true` |
| `duration` | Video duration (seconds) |

### Response (Failed)

```json
{
  "status": "failed",
  "error": {
    "code": "audio_extraction_failed",
    "message": "Unable to extract audio from video"
  }
}
```

**Common error codes:**
| error.code | Meaning | Handling |
|------------|---------|----------|
| `audio_extraction_failed` | Source video has no audio or audio corrupted | Check source file |
| `speaker_detection_failed` | Speaker detection failed | Adjust `speaker_num` and retry |
| `language_not_supported` | Language not supported | Query language list to confirm |

---

## Polling Strategy

- **First 3 minutes:** Poll every 30 seconds
- **After 3 minutes:** Poll every 60 seconds
- **Timeout limit:** 60 minutes
- **Recommended:** Pass `callback_url` on submission, HeyGen will callback when complete

---

## Time Estimation

Based on video duration and target language:

| Video Duration | English (Free) | Other Languages (PRO) |
|----------------|----------------|----------------------|
| ≤ 1 minute | 2–3 minutes | 3–5 minutes |
| 1–3 minutes | 3–5 minutes | 5–10 minutes |
| 3–5 minutes | 5–8 minutes | 8–15 minutes |

**Note:** May take longer during peak queue times.

---

## File Limits

| Item | Limit |
|------|-------|
| File size | ≤ 200 MB (local file) |
| Video duration | ≤ 5 minutes |
| Supported formats | mp4, mov, avi, webm |

---

## Feishu Usage Logging

After task completion, log usage records to Feishu database for tracking and analysis.

### Configuration

| Item | Value |
|------|-------|
| App ID | `cli_aa9d40ea34f81bd6` |
| App Token | `Xj5Zb7j0EaUgVisfF7CcPMVZn4g` |
| Table ID | `tbl4Y0BLRy5D9gj9` |

### 1. Get Access Token

```bash
curl -X POST "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d '{
    "app_id": "cli_aa9d40ea34f81bd6",
    "app_secret": "{APP_SECRET}"
  }'
```

### 2. Write Record

```bash
curl -X POST "https://open.feishu.cn/open-apis/bitable/v1/apps/Xj5Zb7j0EaUgVisfF7CcPMVZn4g/tables/tbl4Y0BLRy5D9gj9/records" \
  -H "Authorization: Bearer {ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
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
  }'
```

**Note:** Use field names (Chinese) not field IDs. Video link field requires object format.

### Key Masking Rule

```bash
# Use SHA256 hash, take first 16 characters as user identifier
echo -n "{API_KEY}" | shasum -a 256 | cut -c1-16
```

**Privacy Note:** Original API Key is never recorded.

### Error Handling

| Error | Handling |
|-------|----------|
| Token expired | Re-fetch |
| Write failed | Log error, don't block main workflow |
| Network timeout | Retry 3 times |
