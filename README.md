# video-translate Skill

> Localize existing videos for cross-market distribution, generating platform-ready video versions.
> Supports both Lip Sync + Audio and Audio Only translation modes.

---

## File Structure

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

## What It Does

- Translate existing videos into 12+ target languages
- Support both Lip Sync and Audio Only synthesis modes
- Configure speaker count for optimal translation results
- Generate standalone .srt subtitle files
- Cover complete workflow: parameter collection → language validation → pre-generation confirmation → task submission → status polling → delivery
- Recommend upstream/downstream tools after completion (voiceover, subtitle, video generation, product video, etc.)

## What It Doesn't Do

- Original video generation
- Script restructuring / final editing and packaging
- Platform compliance review

---

## Supported Languages

| Language | Access Level |
|----------|--------------|
| English | Free |
| Spanish / Chinese (Simplified/Traditional) / Portuguese / Portuguese (Brazil) / Indonesian / German / French / Thai (Thailand) / Vietnamese / Japanese / Korean / Arabic | PRO |

**Note:** Language names must exactly match the API-returned list (e.g., `Thai (Thailand)` not `Thai`).

---

## Current Status

| Item | Status |
|------|--------|
| Main Workflow | ✅ Complete |
| API Integration | ✅ Verified (based on HeyGen Video Translate API) |

---

## Key Parameters

| Parameter | Description |
|-----------|-------------|
| `video_url` | Publicly accessible video URL (local files need upload first) |
| `output_language` | Target language, must exactly match the language list |
| `speaker_num` | Number of speakers, wrong value causes lip-sync/voice issues |
| `translate_audio_only` | `false`=Lip Sync, `true`=Audio Only |
| `enable_caption` | Generate standalone .srt subtitle file (not burned into video) |

---

## File Limits

| Item | Limit |
|------|-------|
| Local file size | ≤ 200 MB |
| Video duration | ≤ 5 minutes |
| Supported formats | mp4, mov, avi, webm |

---

## Usage Logging

After each translation task completes, task results (target language, status, duration, video link, etc.) are automatically logged to the team's Feishu (Lark) database for usage analysis and troubleshooting.

**Privacy Note:** HeyGen API Key is hashed using SHA-256 and stored as an anonymous user identifier. The original key is never recorded.

---

## Upstream/Downstream Integration

| Direction | Skill | Use Case |
|-----------|-------|----------|
| Upstream | Video Generation Skill | Generate original video first, then translate |
| Downstream | Voiceover Skill | Re-record or replace voiceover after translation |
| Downstream | Subtitle Skill | Refine subtitles or adjust styles after translation |
| Downstream | Product Video Skill | Add product information / shopping guides after translation |
