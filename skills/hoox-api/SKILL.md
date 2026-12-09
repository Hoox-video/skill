---
name: hoox-api
description: >
  Guide for interacting with the Hoox public API to generate videos programmatically.
  Use when the user asks to create a video via the Hoox API, integrate Hoox into an application,
  generate scripts or videos programmatically, list voices/avatars, export videos, manage avatars,
  generate image or video assets, search the media library for B-roll or existing assets by describing
  what they show, or analyze a video, image or audio (an ad to take inspiration from, a competitor's
  video, a reference to remake) through the API. Covers authentication, workflow, all endpoints, and credit system.
---

# Hoox API

Base URL: `https://app.hoox.video/api/public/v1`

Full documentation: [docs.hoox.video](https://docs.hoox.video)

## Prerequisites

1. **Pro or Enterprise plan** on [app.hoox.video](https://app.hoox.video) -- API access requires Pro or higher
2. **API key** -- generate in Dashboard > Space Settings > API. Format: `hx_live_...`
3. **Credits** -- generation operations (script, video, export, avatar, asset, media analysis) cost credits; searching the library and reading an analysis are free

## Authentication

All requests require the `Authorization` header:

```
Authorization: Bearer hx_live_your_api_key_here
```

Rate limit: **100 requests/minute** per workspace. Monitor via response headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640995200
```

## Video Creation Workflow

```mermaid
flowchart TD
    A[List voices and avatars] --> B{Script ready?}
    B -- No --> C[POST /script/generate]
    C --> D[POST /generation/start]
    B -- Yes --> D
    D --> E[GET /generation/status/jobId]
    E -- pending/processing --> E
    E -- completed --> F[POST /export/start]
    F --> G[GET /export/status/jobId]
    G -- pending/processing --> G
    G -- completed --> H[Download MP4 from video_url]
```

### Step 1 -- Discover resources

```bash
# List voices (filter by language, gender, tags)
curl -H "Authorization: Bearer $HOOX_API_KEY" \
  "https://app.hoox.video/api/public/v1/voice/list?language=en"

# List avatar looks (filter by gender, place, emotion, etc.)
curl -H "Authorization: Bearer $HOOX_API_KEY" \
  "https://app.hoox.video/api/public/v1/avatar/list?gender=female&place=office"
```

### Step 2 -- Generate script (optional)

```bash
curl -X POST "https://app.hoox.video/api/public/v1/script/generate" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Create a 60-second product demo script for our new wireless earbuds, focusing on benefits, social proof, and a strong call-to-action to buy now.", "duration": 60, "webSearch": true}'
# Response: { "script": "...", "cost": 5, "extractedImages": [...] }
```

### Step 3 -- Start video generation

Three modes: **from prompt** (AI writes script + generates video), **from script** (you provide the script), or **from a plan** (you provide a ready-made montage via `sequence_plan` — see [Plan-based generation](#plan-based-generation-sequence_plan)).

```bash
# From prompt (duration required)
curl -X POST "https://app.hoox.video/api/public/v1/generation/start" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Your prompt here...",
    "duration": 60,
    "voice_id": "VOICE_ID",
    "avatar_id": "AVATAR_LOOK_ID",
    "format": "vertical",
    "animate_image": true
  }'

# From script (voice_id required)
curl -X POST "https://app.hoox.video/api/public/v1/generation/start" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "script": "Your script text here...",
    "voice_id": "VOICE_ID",
    "format": "vertical"
  }'
# Response: { "job_id": "...", "status": "pending", "estimated_credits": 50 }
```

### Step 4 -- Poll generation status

```bash
curl -H "Authorization: Bearer $HOOX_API_KEY" \
  "https://app.hoox.video/api/public/v1/generation/status/$JOB_ID"
# Response: { "job_id": "...", "status": "completed", "result": { "video_id": "...", "cost": 45 } }
```

Poll every 10s. Statuses: `pending` -> `processing` -> `completed` | `failed`.

### Step 5 -- Export to MP4

```bash
curl -X POST "https://app.hoox.video/api/public/v1/export/start" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"video_id": "VIDEO_ID"}'
# Response: { "job_id": "...", "status": "pending", "estimated_credits": 0 }
```

First export for API-generated videos is free (cost included in generation).

### Step 6 -- Poll export status

```bash
curl -H "Authorization: Bearer $HOOX_API_KEY" \
  "https://app.hoox.video/api/public/v1/export/status/$EXPORT_JOB_ID"
# When completed: { "status": "completed", "result": { "video_url": "https://..." } }
```

Poll every 5s. Download the MP4 from `result.video_url`.

## Finding Assets in the Library

The workspace's media library holds every image, video and audio the user uploaded, imported or generated. [`GET /asset/search`](#get-assetsearch) finds them **by what they show**: describe the situation or the shot you need in plain language, in any language, and it returns the closest assets with a description of each. File names and words from a description work too.

Search is free. Search **before** generating a clip or asking the user for a file: reusing an asset costs nothing.

**What it is for:**

- **B-roll for a video** -- one search per sequence of the script, then put the chosen `asset_id` in the [`sequence_plan`](#plan-based-generation-sequence_plan) (`media.asset_id`), with `start_at` set to the result's `matched_at_seconds` so the clip starts on the matching scene.
- **References for a generation** -- a product photo, a character, a place or a style to follow: pass the `asset_id` in `references` of [`/asset/start`](#post-assetstart).
- **Finding a file again** -- "the beach video from last week": a description plus `created_after`, `type` or `folder_id`.

**Write queries like a shot description** -- subject, action, place, framing:

- `a tired man rubbing his eyes in front of a laptop at night`
- `close-up of hands applying cream, bathroom mirror`
- `product bottle on a marble counter, soft morning light`
- `aerial view of a city at night`

**Read the results before using them.** The search always returns the closest assets, even when nothing in the library fits. Check each result's `relevance` (about 1: answers the query; about 0.5: right subject, wrong action, object or framing; about 0: unrelated; absent: not checked, not necessarily irrelevant) and its `description` (one line per scene for a video, `6s: ...`). If nothing fits, make the query more concrete, narrow it with `type=video` or `folder_id`, or generate the asset.

```bash
# 1. One search per sequence of the script
curl -G "https://app.hoox.video/api/public/v1/asset/search" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  --data-urlencode "query=a tired man rubbing his eyes in front of a laptop at night" \
  -d "type=video" -d "limit=5"
# -> { "assets": [ { "asset_id": "69f13e7f65c23fd09f4bf202", "type": "video",
#        "description": "0s: An office at night.\n4s: A man rubs his eyes in front of his laptop.",
#        "duration_seconds": 9.5, "matched_at_seconds": 4, "relevance": 0.96, ... } ] }

# 2. Use the best match in the plan of /generation/start
#   { "text": "We waste 3 hours a day",
#     "media": { "asset_id": "69f13e7f65c23fd09f4bf202", "start_at": 4, "show": "full" } }
```

## Analyzing a Media

The media analysis reads a video, an image or an audio of up to 10 minutes, from the library or from a public URL, and describes what is in it: the words verbatim and dated word by word, the script's structure, the sequences and their shots, the people and their looks, the places, the product, the music and voices, the visual style and art direction, and the editing (transitions, zooms, captions, overlays).

**What it is for:**

- **Taking inspiration from an ad** (a competitor's video, a top performer): read its script and its sequences, then write a new script on the same structure and build a [`sequence_plan`](#plan-based-generation-sequence_plan), searching the library for B-roll that matches each sequence.
- **Comparing several videos** quickly (`light`) before working from one.
- **Answering one precise question** about a media (`reading: "question"`), e.g. "What is the call to action?".
- **Describing a video precisely enough to remake it** -- its style (`style`) or its editing (`editing`).

**Workflow:**

1. [`POST /analysis/pricing`](#post-analysispricing) -- free: the price and the estimated time.
2. [`POST /analysis/start`](#post-analysisstart) -- **debits the estimated price at once, with no confirmation step.** Before a `medium` or `max` reading, tell the user the price and wait for their go-ahead.
3. [`GET /analysis/status/{request_id}`](#get-analysisstatusrequest_id) -- every 10-30s until `status` is `ready` or `failed`.
4. [`GET /analysis/{media_id}`](#get-analysismedia_id) -- free, as often as needed: ask only the parts you need.

**Readings** (what to read) and **depths** (how far):

| Reading | Gives |
|---------|-------|
| `question` | One precise question (3-500 chars), answered in a few sentences. No `depth`. |
| `script` | The words, verbatim and dated, and their structure. From `medium`: the voice, the diction and the music. |
| `style` | The visual family and rendering. From `medium`: the art direction. |
| `full` | Everything but the editing: format, people, places, product, sequences, script. From `medium`: audio, looks, style with art direction. |
| `editing` | Videos only, never part of `full`: transitions, editing zooms, captions and their emphasized words, overlays. |

| Depth | Use it |
|-------|--------|
| `light` | Quick and cheap: to compare several media and pick one |
| `medium` | To draw strong inspiration from one media |
| `max` | Everything, double-checked, to reproduce one media identically. The most expensive |

Choose the lightest reading that answers. An image has no script, audio or editing; an audio has only its script and its sound.

**Cost** of a video: credits ≈ base + seconds × per second.

| Reading | `light` | `medium` | `max` |
|---------|---------|----------|-------|
| `script` | 0.14 + 0.0048/s | 0.41 + 0.0036/s | 0.34 + 0.014/s |
| `style` | 0.22 + 0.0059/s | 2.05 + 0.0043/s | 3.52 + 0.025/s |
| `full` | 0.78 + 0.0064/s | 5.17 + 0.087/s | 6.67 + 0.17/s |
| `editing` | 0.34 + 0.039/s | 0.70 + 0.061/s | 1.56 + 0.14/s |

For a 30-second video: `script light` 0.28, `full light` 0.97, `full medium` 7.59, `full max` 11.52, `editing medium` 2.48 credits. A question: 0.23 + 0.0049/s, or 0.1-0.7 on a media already analyzed. An image: 0.37-0.68 at `light`/`medium`, 2.38 at `max`. Always confirm with `/analysis/pricing`.

- The estimate is debited at launch; when the analysis ends, the charge is adjusted to the actual cost, up or down.
- A reading the workspace already paid for (same depth or deeper; a `full` also covers `script` and `style`) is free and answers at once. A deeper reading later deducts what was paid for the same reading at a lower depth.
- A media whose length is unknown up front (an audio analyzed for the first time, a URL whose length cannot be read) is priced as 10 minutes; the difference is given back at the end.
- A failed analysis gives its credits back.

**Reading a large analysis** -- a `full max` of a long video is large. Read `parts=overview` first: its `availability` gives each part's size in tokens. Then ask only what you need: a short view (`sequences.detail=brief`), some entries (`sequences.ids=S03,S04`), a time window (`from=10&to=20`) or some fields (`sequences.fields=shot.shot_size`). For a language model, `format=text` returns a compact text in pages of about `budget_tokens`: call again with `next_query` until it is absent.

```bash
# 1. Price, then start a full medium analysis of a library video
curl -X POST "https://app.hoox.video/api/public/v1/analysis/pricing" \
  -H "Authorization: Bearer $HOOX_API_KEY" -H "Content-Type: application/json" \
  -d '{"media_id": "ASSET_ID", "reading": "full", "depth": "medium"}'
# -> { "estimated_credits": 7.59, "eta_s": 152, "cached": false, "balance": 240.5 }

curl -X POST "https://app.hoox.video/api/public/v1/analysis/start" \
  -H "Authorization: Bearer $HOOX_API_KEY" -H "Content-Type: application/json" \
  -d '{"media_id": "ASSET_ID", "reading": "full", "depth": "medium"}'
# -> { "request_id": "REQ_ID", "status": "running", "media_id": "ASSET_ID", "estimated_credits": 7.59, "eta_s": 152 }

# 2. Poll until ready
curl -H "Authorization: Bearer $HOOX_API_KEY" \
  "https://app.hoox.video/api/public/v1/analysis/status/REQ_ID"

# 3. Read the script and a short view of the sequences, as text for a model
curl -G -H "Authorization: Bearer $HOOX_API_KEY" \
  "https://app.hoox.video/api/public/v1/analysis/ASSET_ID" \
  -d "parts=script,sequences" -d "sequences.detail=brief" -d "format=text"
```

## Webhooks

Pass `webhook_url` in generation/export/avatar requests to receive async POST notifications instead of polling.

5 task types with different payload structures:

| Task | Identifier fields | Triggered by |
|------|------------------|--------------|
| `video_generate` | `job_id` | `/generation/start` |
| `video_export` | `job_id` | `/export/start` |
| `avatar_create` | `avatar_id`, `look_id` | `/avatar/create` |
| `avatar_edit` | `avatar_id`, `look_id` | `/avatar/edit` |
| `asset_generation` | `asset_id` | `/asset/start` |

Success payload examples:

```json
{
  "task": "video_generate",
  "job_id": "run_abc123",
  "status": "completed",
  "result": { "video_id": "...", "thumbnail_url": "...", "cost": 5 }
}
```

```json
{
  "task": "asset_generation",
  "asset_id": "asset_abc123",
  "status": "completed",
  "result": {
    "asset_url": "https://cdn.hoox.video/assets/...",
    "asset_type": "video",
    "width": 1920,
    "height": 1080,
    "duration_seconds": 6
  }
}
```

Failure payload: same structure with `"status": "failed"` and `"error": { "code": "...", "message": "..." }`.

Retry behavior: 3 attempts with 1s, 2s, 4s delays. Your endpoint must respond 200 within 10s.

## Error Handling

All errors follow one of these formats:

```json
{
  "error": "Error message",
  "code": "ERROR_CODE"
}
```

Or for validation errors:

```json
{
  "error": "Validation failed",
  "details": [{ "code": "ERROR_CODE", "message": "Details", "field": "param_name" }]
}
```

| Code | Status | Description |
|------|--------|-------------|
| `invalid_api_key` | 401 | Invalid or missing API key |
| `plan_required` | 403 | Pro plan or higher required |
| `insufficient_credits` | 402 | Not enough credits |
| `rate_limit_exceeded` | 429 | Too many requests |
| `missing_content` | 400 | No prompt/script/voice_url/avatar_url provided |
| `missing_voice` | 400 | Script provided without voice_id |
| `invalid_voice_id` | 400 | Voice ID not found |
| `invalid_avatar_id` | 400 | Avatar look ID not found |
| `invalid_format` | 400 | Invalid video format |
| `job_not_found` | 404 | Job ID not found |
| `unauthorized_job` | 403 | Job belongs to another space |
| `video_not_found` | 404 | Video ID not found |

---

## Endpoint Reference

### POST /script/generate

Generate an AI video script from a prompt. [Full docs](https://docs.hoox.video/api-reference/script/generate)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `prompt` | string | Yes | Script topic/instructions (max 10,000 chars) |
| `duration` | number | No | Target duration in seconds (10-600, default: 60) |
| `urls` | string[] | No | URLs to extract content from (max 10) |
| `webSearch` | boolean | No | Enable web search for context (default: false) |

Response: `{ "script": "...", "cost": 5, "extractedImages": ["https://..."] }`

---

### POST /generation/start

Start async video generation. Returns a `job_id` to poll. [Full docs](https://docs.hoox.video/api-reference/generation/start)

Two modes: provide `prompt` (AI generates script then video) or provide `script` directly.
At least one of `prompt`, `script`, `voice_url`, or `avatar_url` must be provided.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `prompt` | string | Conditional | Video topic. Requires `duration`. |
| `duration` | number | Conditional | Duration in seconds (10-600). Required with `prompt`. |
| `script` | string | Conditional | Pre-written script. Requires `voice_id`. |
| `voice_id` | string | Conditional | Voice ID from `/voice/list`. Required with `script` (unless `avatar_url`). |
| `voice_url` | string | No | URL to custom voice audio file |
| `avatar_id` | string | No | Avatar **look** ID from `/avatar/list` |
| `avatar_url` | string | No | URL to custom avatar image |
| `format` | string | No | `vertical` (default), `square`, `ads`, `custom` |
| `width` | number | No | Custom width 1-5000 (only with `format: "custom"`) |
| `height` | number | No | Custom height 1-5000 (only with `format: "custom"`) |
| `media_urls` | string[] | No | URLs to images/videos to include |
| `web_urls` | string[] | No | URLs to extract content from (max 10) |
| `web_search` | object | No | `{ script?: boolean, images?: boolean }` |
| `animate_image` | boolean | No | Animate still images into video clips (Pro/Enterprise) |
| `animate_mode` | string | No | `standard` or `pro` |
| `animate_image_max` | number | No | Max images to animate |
| `emotion_enhancement` | boolean | No | Enhance voice emotions |
| `use_veo3` | boolean | No | Use Veo 3 for avatar rendering |
| `webhook_url` | string | No | URL for completion callback |
| `use_space_media` | boolean | No | Use media from space library (default: true) |
| `save_media_to_space` | boolean | No | Save generated media to space (default: true) |
| `enable` | object | No | `{ subtitles?: boolean, broll?: boolean, music?: boolean, transitions?: boolean }` |
| `sequence_plan` | array | No | Ready-made editing plan (flat array of speech blocks). **Takes precedence over `prompt`/`script`.** See [Plan-based generation](#plan-based-generation-sequence_plan). |

Response (201): `{ "job_id": "run_abc123", "status": "pending", "estimated_credits": 50 }`

#### Plan-based generation (`sequence_plan`)

Instead of letting Hoox decide the montage, you can hand it a **plan that describes the video sequence by sequence** — the exact text, media, avatar look, and voice for each moment. This is ideal for an agent that knows what the video should contain but shouldn't have to reason about editing.

**Key rules:**

- **The plan wins over everything.** When `sequence_plan` is present, `prompt` and `script` are ignored and the video is assembled exactly as described. Everything the plan does *not* specify — word timings, subtitles, music, transitions, and missing B-roll — stays automatic.
- **Fill in as little as possible.** The top-level `voice_id` and `avatar_id` of the request are the **defaults** for the whole plan. Only set a voice or a look *inside* the plan to **override** the default on a specific block or sequence (e.g. a different speaker, or the same person in another look). This keeps plans small.
- **Never give timings for spoken text.** Word timings are always computed from the generated audio. `duration_ms` is only for silent sequences.

`sequence_plan` is a **flat array of speech blocks** in playback order — two nested levels:

- **Each array entry is a speech block** = one speaker talking continuously (one voice, one parent avatar, one audio track). A block is either fully spoken or fully silent, and its audio index is derived automatically from its position in the array — you never set it.
- **`sequences[]`** — visual fragments inside a block, in playback order. Each carries a bit of `text`, plus an optional media and avatar look.

> **Split into several blocks — don't cram everything into one.** Each block is one continuous take by one speaker. Start a new block whenever the speaker, voice, or avatar changes, and for a longer video break the speech into a handful of blocks rather than a single giant block with every sequence inside.

> **Sequences can be sub-parts of a sentence, not just whole sentences.** Cut wherever you want the visuals to change: put a media on the first half of a sentence and switch to a close-up look on the second half, e.g. `[{ "text": "We waste 3 hours a day", "media": {...} }, { "text": "without even noticing.", "look_id": "..." }]`. The text of a block's sequences is concatenated and spoken as one continuous line — the splits only drive the montage, not the delivery.

**Speech block fields (each array entry):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sequences` | array | Yes | Visual fragments of this block, in playback order (min 1) |
| `voice_id` | string | No | Voice for the whole block. Falls back to the request-level `voice_id`. Ignored for silent blocks |
| `avatar_id` | string | No | Parent avatar of the block. Falls back to the request-level `avatar_id` |
| `look_id` | string | No | Default avatar look for the block's sequences |
| `audio_url` | string | No | Pre-recorded audio URL for the block — skips voice generation for it |

**`sequence` fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `text` | string \| null | Yes | Spoken text — a whole sentence **or just a fragment** of one. `null` = silent sequence (needs `duration_ms`, and must be alone in its own block) |
| `duration_ms` | number | Conditional | Fixed duration in ms. Only for silent sequences (`text: null`) |
| `look_id` | string | No | Avatar look override for this sequence only |
| `media` | object | No | Media shown during this sequence (see below). Omit it to let auto B-roll fill the slot — only happens when **no** sequence of the whole plan carries a media |

**`media` fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `asset_id` | string | Conditional | Media id from your space library. Takes precedence over `url` |
| `url` | string | Conditional | Public URL of an image or video. Provide `asset_id` **or** `url` |
| `show` | string | No | How it covers the avatar: `full` (whole frame), `half` (split with avatar), `background` (behind avatar on green screen), `hide` (attached, not shown). Default `hide` |
| `start_at` | number | No | For videos: trim the source to start at this time (seconds) |

**Silent pauses:** to insert a pause, add a dedicated block with a single silent sequence and no `voice_id`: `{ "sequences": [{ "text": null, "duration_ms": 1200 }] }`.

**Example — two speakers, a sentence split across sequences (media then look), and a pause:**

```bash
curl -X POST "https://app.hoox.video/api/public/v1/generation/start" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "voice_id": "VOICE_FEMALE_ID",
    "avatar_id": "LOOK_DEFAULT_ID",
    "format": "vertical",
    "sequence_plan": [
      {
        "sequences": [
          { "text": "We waste 3 hours a day", "media": { "asset_id": "ASSET_ID", "show": "full" } },
          { "text": "without even noticing.", "look_id": "LOOK_CLOSEUP_ID" }
        ]
      },
      {
        "sequences": [ { "text": null, "duration_ms": 1200 } ]
      },
      {
        "voice_id": "VOICE_MALE_ID",
        "look_id": "LOOK_SECOND_SPEAKER_ID",
        "sequences": [
          { "text": "Oh yeah? How come?", "media": { "url": "https://your-domain.com/chart.jpg", "show": "half" } }
        ]
      }
    ]
  }'
```

Plan-specific errors: `INVALID_PLAN` (400, schema validation failed — offending field in `details`) and `PLAN_RESOLUTION_FAILED` (404, a `voice_id`/`avatar_id`/`look_id` in the plan does not exist in your space). Unresolvable media (`asset_id`/`url`) are skipped silently rather than failing.

---

### GET /generation/status/{jobId}

Poll video generation progress. [Full docs](https://docs.hoox.video/api-reference/generation/status)

Status values: `pending`, `processing`, `completed`, `failed`.

When completed:

```json
{
  "job_id": "run_abc123",
  "status": "completed",
  "progress_step": 100,
  "current_step": null,
  "result": {
    "video_id": "vid_xyz789",
    "thumbnail_url": "https://...",
    "duration": 62.5,
    "cost": 45,
    "created_at": "2025-01-15T10:30:00.000Z"
  }
}
```

When failed: `{ "status": "failed", "error": { "code": "GENERATION_FAILED", "message": "..." } }`

---

### POST /export/start

Export a completed video to downloadable MP4. [Full docs](https://docs.hoox.video/api-reference/export/start)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `video_id` | string | Yes | Video ID from generation result |
| `format` | string | No | `vertical`, `square`, `ads`, `custom` |
| `width` | number | No | Custom width 1-5000 (with `format: "custom"`) |
| `height` | number | No | Custom height 1-5000 (with `format: "custom"`) |
| `avatar_model` | string | No | `standard`, `premium`, `ultra`, `veo-3-fast`, `veo-3`, `veo-3-lite`, `omni-flash`, `ora-lite`, `ora-standard`, `ora-pro`, `seedance-2`, `seedance-2-fast`, `seedance-2-1080p` |
| `webhook_url` | string | No | URL for completion callback |

Avatar model compatibility:
- Avatars with `previewUrl` (video-based) -> only `standard`
- Avatars without `previewUrl` (image-based) -> `premium`, `ultra`, `veo-3`, `veo-3-fast`, `veo-3-lite`, `omni-flash`, `ora-lite`, `ora-standard`, `ora-pro`, `seedance-2`, `seedance-2-fast`, `seedance-2-1080p`
- Videos created with `use_veo3: true` -> `veo-3`, `veo-3-fast`, or other AI models

### Export Credit Costs

Total cost = Base export cost + High resolution surcharge + Avatar model cost.

| Component | Condition | Cost |
|-----------|-----------|------|
| **Base Export** | API-generated video | **0 credits** (included) |
| | Dashboard-created video | 5 credits / 30s |
| **High Res** | > 1920px (W) OR > 1080px (H) | +2.5 credits / 30s |
| **Avatar Model** | `standard` | Free |
| | `premium` | 0.8 credits / sec (visibility) |
| | `ultra` | 2.3 credits / sec (visibility) |
| | `veo-3-fast` / `veo-3-lite` (1080p) | 2.3 credits / sec (8s segments) |
| | `veo-3` | 5 credits / sec (8s segments) |
| | `veo-3-lite` (720p) | 0.5 credits / sec (4s/6s segments) |
| | `ora-lite` | 0.5 credits / sec (8s segments) |
| | `ora-standard` | 1 credits / sec (8s segments) |
| | `ora-pro` | 2 credits / sec (8s segments) |
| | `seedance-2` | varies |
| | `seedance-2-fast` | varies |
| | `seedance-2-1080p` | varies |

*Note: Premium/Ultra models bill by visibility duration; Veo/Ora bill by fixed segments.*

First export for API-generated videos is free.

Response (201): `{ "job_id": "run_export_456", "status": "pending", "estimated_credits": 0 }`

---

### GET /export/status/{jobId}

Poll export progress. [Full docs](https://docs.hoox.video/api-reference/export/status)

When completed:

```json
{
  "job_id": "run_export_456",
  "status": "completed",
  "progress": 100,
  "result": {
    "video_url": "https://cdn.hoox.video/exports/...",
    "thumbnail_url": "https://...",
    "cost": 0,
    "created_at": "2025-01-15T10:35:00.000Z"
  }
}
```

---

### POST /video/duplicate

Duplicate a completed video, optionally changing voice and/or avatar. [Full docs](https://docs.hoox.video/api-reference/video/duplicate)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `video_id` | string | Yes | Source video ID |
| `voice_id` | string | No | New voice ID (re-generates audio) |
| `avatar_look_id` | string | No | New avatar look ID |

Response (201): `{ "video_id": "...", "status": "done", "changes_applied": { "voice_changed": true, "avatar_changed": false } }`

The duplicated video needs to be exported via `/export/start` to get the final MP4.

---

## Asset Generation

Assets are standalone AI-generated images or videos (not tied to the video generation workflow).

### Asset organization & lineage

Two habits keep the user's asset library clean and traceable — apply them by default, and proactively tell the user you're doing so.

**Organization — group project/batch work in a dedicated folder.** Whenever the user works on a named project or asks for several related assets (a batch), create one asset folder up front and route every generation into it via `folder_id`.

1. `GET /folder/list?type=assets` — reuse an existing folder instead of creating a duplicate.
2. `POST /folder/create` — `{ "name": "Summer Campaign", "type": "assets" }` → returns the folder `id`.
3. Pass that `id` as `folder_id` on each `/asset/start` call for the project.

Folders can also be created for the video library with `type: "videos"`.

**Lineage — preserve the edit history with `parent_media_id`.** Whenever a generation is *derived* from an existing asset (edit, animation / image-to-video, upscale, restyle, variation), set `parent_media_id` to the **source asset's id**. This links the new output to its source in the dashboard's history tree so the full chain stays visible (and the output inherits the source's folder).

The reference input and `parent_media_id` are distinct — set **both**: the source goes in `references`/named slot (so the model receives it) *and* in `parent_media_id` (so the lineage is recorded).

```bash
# Animate an existing image asset, keeping the dashboard history chain
curl -X POST "https://app.hoox.video/api/public/v1/asset/start" \
  -H "Authorization: Bearer $HOOX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "video",
    "model": "grok-imagine-video",
    "prompt": "The subject turns slowly toward the camera.",
    "references": [ { "asset_id": "asset_abc123" } ],
    "parent_media_id": "asset_abc123"
  }'
```

### GET /asset/models

List available AI models for image/video generation.

Query params: `type` (`image` or `video`), `provider`, `tag`.

Providers: `google`, `openai`, `sora`, `kling`, `seedance`, `zimage`, `flux`, `gemini`, `reve`, `bytedance`, `xai`, `other`.

Tags: `text-to-image`, `image-to-video`, `text-to-video`, `upscale`, etc.

Current models (non-exhaustive — call the endpoint for the live list):

| Model | Type | Provider | Notes |
|-------|------|----------|-------|
| `veo-3.1` / `veo-3.1-fast` / `veo-3.1-lite` | video | google | Text-to-video with audio |
| `veo-3.1-flf` | video | google | First & last frame slots (`first_frame`, `last_frame`) |
| `veo-3.1-extend` | video | google | Extend existing video (`source_video` slot) |
| `gemini-omni-video` | video | google | |
| `kling-v3-pro` / `kling-v3-standard` | video | kling | |
| `kling-v3-motion-pro` / `kling-v3-motion-standard` | video | kling | Motion control (`start_image`, `motion_video`) |
| `kling-o3-pro` / `kling-o3-standard` | video | kling | |
| `kling-o3-edit-pro` / `kling-o3-edit-standard` | video | kling | Edit video (`source_video` slot) |
| `kling-pro` / `kling-standard` | video | kling | Kling 2.6, named slots (`start_image`, `end_image`) |
| `kling-2.5-standard` | video | kling | |
| `kling-2.6-motion-pro` / `kling-2.6-motion-control` | video | kling | Motion control |
| `seedance-2.0` / `seedance-2.0-fast` / `seedance-2.0-ugc` | video | bytedance | |
| `seedance-1.5` | video | bytedance | |
| `sora-2` / `sora-2-pro` | video | sora | |
| `grok-imagine-video` | video | xai | |
| `grok-imagine-video-edit` | video | xai | Edit video (`source_video` slot) |
| `upscale-video` | video | bytedance | Upscale video (`source_video` slot) |
| `flux-2-pro` / `flux-2-max` | image | flux | |
| `gpt-image-2` | image | openai | |
| `grok-imagine-image` | image | xai | |
| `nano-banana-2` / `nano-banana-pro` | image | gemini | |
| `seedream-4.5` / `seedream-5-lite` | image | bytedance | |
| `reve` / `reve-fast` | image | reve | |
| `z-image-turbo` | image | zimage | |

```json
{
  "models": [
    {
      "name": "flux-2-pro",
      "label": "Flux 2 Pro",
      "type": "image",
      "provider": "flux",
      "tags": ["text-to-image"],
      "base_cost": 2,
      "has_audio": false,
      "max_resolution": "4k",
      "required_plans": [],
      "capabilities": {
        "max_images": 4,
        "min_images": 0,
        "supported_aspect_ratios": ["1:1", "16:9", "9:16", "3:2", "2:3", "4:3", "3:4"],
        "default_aspect_ratio": "1:1"
      }
    }
  ],
  "count": 1
}
```

### GET /asset/models/{name}

Get full details for a specific model. Returns everything from the list plus:
- `max_prompt_length`
- `restricted_countries`
- `settings`: configurable options (key, type, label, default, options)
- `input_schema`: JSON-schema-style description of accepted inputs

---

### POST /asset/pricing

Calculate credit cost before starting a generation.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | Model name |
| `duration` | number | No | Target duration in seconds (e.g. `6`, `10`) |
| `resolution` | string | No | e.g. "720p", "1080p" |
| `model_settings` | object | No | Extra model-specific settings |
| `image_count` | number | No | Number of reference images |
| `generation_count` | number | No | Number of outputs (default 1) |

```json
{
  "model": "kling-v3-pro",
  "cost_per_generation": 8,
  "total_cost": 16,
  "currency": "credits",
  "generation_count": 2,
  "normalized": {
    "duration": "6s",
    "duration_in_seconds": 6
  }
}
```

---

### POST /asset/start

Start an AI asset generation job. Returns immediately with asset IDs.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | `image` or `video` |
| `model` | string | Yes | Model name from `/asset/models` |
| `prompt` | string | Yes | Description of the desired output |
| `references` | array | No | Generic reference inputs (most models). Each item must set exactly one of: `{"url": "https://..."}` (direct URL), `{"asset_id": "..."}` (existing space asset), or `{"avatar_id": "..."}` (space avatar). |
| `[slot_name]` | object | Depends | Named input slots for models that have `inputSlots` (e.g. `start_image`, `end_image`, `motion_video`). Each value: `{"url": "..."}`, `{"asset_id": "..."}`, or `{"avatar_id": "..."}`. Check `/asset/models/{name}` `input_schema` for slot names and requirements. Cannot be combined with `references`. |
| `generation_count` | number | No | Number of outputs to generate (1–4, default 1) |
| `duration` | number | No | Video duration in seconds (e.g. `4`, `6`, `8`, `10`) |
| `aspect_ratio` | string | No | `"16:9"`, `"9:16"`, `"1:1"`, `"3:2"`, `"2:3"`, `"4:3"`, `"3:4"`, `"auto"` |
| `resolution` | string | No | `"720p"`, `"1080p"`, `"4k"` (model-dependent) |
| `model_settings` | object | No | Extra model-specific options (see `/asset/models/{name}`) |
| `parent_media_id` | string | No | **Source asset this generation is derived from** (edit, animation, upscale, restyle, variation). Links the output to its source in the dashboard history tree and inherits the source's folder. Set it in addition to passing the source as a reference. See [Organization & lineage](#asset-organization--lineage). |
| `folder_id` | string | No | Asset folder to save the output(s) into (from `/folder/create` or `/folder/list`). Ignored when `parent_media_id` is set. See [Organization & lineage](#asset-organization--lineage). |
| `avatar_description` | string | No | Seedance UGC only — subject appearance/actions |
| `webhook_url` | string | No | URL for async completion callback |

**Reference inputs — two modes:**

*Generic mode* (most text-to-image / text-to-video models):
```json
{
  "references": [
    { "url": "https://cdn.example.com/photo.jpg" },
    { "asset_id": "asset_abc123" },
    { "avatar_id": "avatar_xyz789" }
  ]
}
```

*Named slot mode* (image-to-video and similar models — check `input_schema` from `/asset/models/{name}`):
```json
{
  "start_image": { "url": "https://cdn.example.com/start.jpg" },
  "end_image":   { "asset_id": "asset_abc123" }
}
```

Credits are debited immediately. Poll `/asset/status/{assetId}` to track progress.

Response (201):
```json
{
  "asset_ids": ["asset_abc123"],
  "status": "generating",
  "cost_per_generation": 8,
  "total_cost": 8,
  "count": 1
}
```

---

### GET /asset/status/{assetId}

Check the status of an asset generation job.

Status values: `pending` → `generating` → `completed` | `failed`.

Poll every 5–10s.

When completed:
```json
{
  "asset_id": "asset_abc123",
  "status": "completed",
  "type": "video",
  "url": "https://cdn.hoox.video/assets/...",
  "thumbnail_url": "https://...",
  "width": 1920,
  "height": 1080,
  "duration_seconds": 6,
  "cost": 8,
  "created_at": "2025-01-15T10:30:00.000Z",
  "generation_params": {
    "model": "kling-v3-pro",
    "prompt": "...",
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "duration": "6s"
  }
}
```

When failed: `{ "status": "failed", "error": { "code": "...", "message": "..." } }`

---

### GET /asset/search

Search the media library by what assets show, from a plain-language query. Free. See [Finding Assets in the Library](#finding-assets-in-the-library). [Full docs](https://docs.hoox.video/api-reference/assets/search)

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `query` | string | Yes | What to look for, in plain language, any language (2-200 chars) |
| `type` | string | No | `image`, `video` or `audio` |
| `folder_id` | string | No | Search one asset folder, subfolders included |
| `generated` | boolean | No | `true`: AI-generated only; `false`: uploaded or imported only |
| `created_after` / `created_before` | string | No | ISO 8601 date or datetime (a date alone is midnight UTC) |
| `limit` | number | No | 1-50, default 15 |
| `offset` | number | No | Pass the previous response's `next_offset` for the next page |

Response (200) -- best first; fields that do not apply are omitted:

```json
{
  "assets": [
    {
      "asset_id": "69f13e7f65c23fd09f4bf202",
      "type": "video",
      "name": "beach-broll.mp4",
      "description": "0s: A couple walks barefoot along the shoreline at sunset.\n6s: Close-up of their hands, waves in the background.",
      "url": "https://cdn.hoox.video/medias/beach-broll.mp4",
      "folder_id": "6a1f0c2e9b7d4c0012ab34cd",
      "duration_seconds": 12.4,
      "matched_at_seconds": 6,
      "relevance": 0.98
    }
  ],
  "next_offset": 15
}
```

- `asset_id` works everywhere an asset is taken: `media.asset_id` in a `sequence_plan`, `references` in `/asset/start`, `media_id` in `/analysis/*`, `/asset/status/{assetId}`.
- `description` is cut at about 1,000 characters and may be absent on an asset not yet analyzed. `matched_at_seconds`: where the matching scene of a multi-scene video starts. `relevance`: 0-1, checked on the first 30 results only.
- Only completed assets of the media library are searched (no voices, music or avatars). A new asset becomes searchable shortly after it is added. Only the best few hundred results can be reached: refine the query rather than paging far.
- Errors: `missing_field` / `invalid_value` / `invalid_format` (400, `field` names the parameter), `not_found` (404, unknown `folder_id`). Rate limit: 120 searches/minute per space.

---

### POST /folder/create

Create an asset or video folder to organize the library. See [Asset organization & lineage](#asset-organization--lineage).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Folder display name |
| `type` | string | No | `assets` (default) or `videos` |
| `parent_folder_id` | string | No | Existing folder of the same type to nest under (omit/`null` for a root folder) |

Response (201):
```json
{
  "id": "folder_abc123",
  "name": "Summer Campaign",
  "type": "assets",
  "parent_folder_id": null,
  "created_at": "2025-01-15T10:30:00.000Z"
}
```

Use the returned `id` (for an asset folder) as `folder_id` in `/asset/start`. An invalid `type` or an unknown/mismatched `parent_folder_id` returns `400 invalid_value`.

---

### GET /folder/list

List the folders in the space. Use it to reuse an existing folder's `id` before creating a new one.

Query params: `type` (`assets` or `videos`) — omit to return folders of all types.

Response (200):
```json
{
  "folders": [
    { "id": "folder_abc123", "name": "Summer Campaign", "type": "assets", "parent_folder_id": null, "created_at": "2025-01-15T10:30:00.000Z" }
  ]
}
```

---

### GET /voice/list

List available voices. [Full docs](https://docs.hoox.video/api-reference/voices/list)

Query params: `language`, `gender`, `tags` (comma-separated), `onlyPublic` (`true` to exclude custom voices).

```json
[
  {
    "id": "voice_en_sarah",
    "name": "Sarah",
    "language": "en",
    "accent": "American",
    "gender": "female",
    "tags": ["professional", "warm"],
    "preview": "https://...",
    "source": "config"
  }
]
```

### GET /voice/{id}

Get a single voice by ID. [Full docs](https://docs.hoox.video/api-reference/voices/get)

Same response shape as list items.

---

### GET /avatar/list

List available avatar looks. [Full docs](https://docs.hoox.video/api-reference/avatars/list)

Query params (all optional, comma-separated for multi-value):

| Param | Values |
|-------|--------|
| `gender` | `male`, `female` |
| `age_range` | `senior`, `adult`, `young_adult`, `adolescent` |
| `ethnicity` | `black-or-african-american`, `white-western-european`, `white-eastern-european`, `hispanic-or-latino`, `middle-eastern-or-north-african`, `east-asian`, `southeast-asian`, `south-asian` |
| `hair_color` | `black`, `brown`, `blonde`, `red`, `gray`, `white`, `bald` |
| `place` | `bathroom`, `beach`, `car`, `bedroom`, `podcast`, `home`, `office`, `gym`, `outdoor`, `kitchen`, `restaurant`, `studio`, `street`, `store`, `cafe`, `classroom`, `hospital`, `hotel`, `park`, `other` |
| `action` | `working`, `eating`, `drinking`, `cooking`, `exercising`, `reading`, `driving`, `listening_to_music`, `presenting`, `calling`, `relaxing`, `shopping`, `traveling`, `applying_skincare` |
| `emotion` | `happy`, `calm`, `focused`, `relaxed`, `neutral`, `excited`, `confident`, `sad`, `skeptical`, `bored`, `engaged` |
| `accessories` | `microphone`, `laptop`, `phone`, `headphones`, `earbuds`, `glasses`, `watch`, `drink`, `skincare`, `book`, `bag`, `camera`, `pillow`, `earrings`, `necklace`, `bracelet`, `ring` |
| `selfie` | `true`, `false` |
| `onlyPublic` | `true` to exclude custom avatars |

```json
[
  {
    "id": "look_abc123",
    "avatar_id": "avatar_emma",
    "avatar_name": "Emma",
    "look_name": "Office Professional",
    "gender": "female",
    "age_range": "adult",
    "ethnicity": "white-western-european",
    "hair_color": "brown",
    "place": "office",
    "accessories": ["laptop"],
    "action": "working",
    "emotion": "focused",
    "selfie": false,
    "format": "vertical",
    "thumbnail": "https://...",
    "preview": "https://...",
    "model_available": ["standard"]
  }
]
```

`model_available`: `["standard"]` = video-based avatar, `["premium", "ultra", "veo-3", "veo-3-fast", "veo-3-lite", "omni-flash", "ora-lite", "ora-standard", "ora-pro", "seedance-2", "seedance-2-fast", "seedance-2-1080p"]` = image-based avatar.

Use the look `id` as `avatar_id` in `/generation/start`.

### GET /avatar/{id}

Get avatar details with all its looks. [Full docs](https://docs.hoox.video/api-reference/avatars/get)

```json
{
  "id": "avatar_emma",
  "name": "Emma",
  "gender": "female",
  "age": "30",
  "age_range": "adult",
  "ethnicity": "white-western-european",
  "hair_color": "brown",
  "thumbnail": "https://...",
  "looks": [
    {
      "id": "look_abc123",
      "name": "Office Professional",
      "place": "office",
      "accessories": ["laptop"],
      "action": "working",
      "emotion": "focused",
      "selfie": false,
      "format": "vertical",
      "thumbnail": "https://...",
      "preview": "https://...",
      "status": "ready",
      "model_available": ["standard"]
    }
  ]
}
```

### GET /avatar/{id}/look/{lookId}

Get a specific look. [Full docs](https://docs.hoox.video/api-reference/avatars/get-look)

```json
{
  "id": "look_abc123",
  "avatar_id": "avatar_emma",
  "avatar_name": "Emma",
  "look_name": "Office Professional",
  "gender": "female",
  "age_range": "adult",
  "ethnicity": "white-western-european",
  "hair_color": "brown",
  "place": "office",
  "accessories": ["laptop"],
  "action": "working",
  "emotion": "focused",
  "selfie": false,
  "format": "vertical",
  "thumbnail": "https://...",
  "preview": "https://...",
  "model_available": ["standard"],
  "status": "ready",
  "error_message": null
}
```

---

### POST /avatar/create

Create a custom avatar from a prompt or images. [Full docs](https://docs.hoox.video/api-reference/avatars/create)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `prompt` | string | No | Description for AI-generated avatar |
| `style` | string | No | `iphone` (default), `selfie`, `podcast`, `car`, `conference`, `raw` |
| `format` | string | No | `vertical` (default) or `horizontal` (only for prompt-based) |
| `resolution` | string | No | `2K` (default) or `4K` (costs more credits) |
| `name` | string | No | Avatar name |
| `place` | string | No | Location/setting description |
| `imageUrls` | string[] | No | Alias for `images` |
| `images` | string[] | No | Array of image URLs to use as-is for looks (not reference) |
| `elementImages` | string[] | No | Reference images for the AI to incorporate (logos, products) |
| `webhook_url` | string | No | URL for completion callback |

Provide either `prompt` (AI generates image) or `images` (use provided images directly).

**Credit Costs:**
- **Prompt-based (2K)**: 2 credits
- **Prompt-based (4K)**: 4 credits
- **Image-based**: Free

Response (201): `{ "avatar_id": "...", "look_id": "..." }`

Generation happens in background. Poll with `/avatar/status` or use `webhook_url`.

### POST /avatar/edit

Create a new look for an existing avatar. [Full docs](https://docs.hoox.video/api-reference/avatars/edit)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `avatar_id` | string | Yes | Avatar ID |
| `look_id` | string | Yes | Source look ID to use as reference |
| `prompt` | string | Yes | Description of the new look |
| `format` | string | No | `vertical` or `horizontal` |
| `resolution` | string | No | `2K` (default) or `4K` (costs more credits) |
| `style` | string | No | `selfie`, `podcast`, `car`, `iphone`, `conference`, `raw` |
| `upscale` | boolean | No | Upscale generated image (+1.5 credits) |
| `imageUrls` | string[] | No | Additional reference images |
| `look_name` | string | No | Name for the new look |
| `place` | string | No | Location/setting |
| `tags` | string[] | No | Tags for the new look |
| `webhook_url` | string | No | URL for completion callback |

If `avatar_id` refers to a public avatar, it is automatically duplicated to your space.

**Credit Costs:**
- **Base (2K)**: 2 credits
- **Base (4K)**: 4 credits
- **Upscale**: +1.5 credits

Response (201): `{ "avatar_id": "...", "look_id": "..." }`

### GET /avatar/status

Check avatar look generation status. [Full docs](https://docs.hoox.video/api-reference/avatars/status)

Query params: `avatar_id` (required), `look_id` (required).

Status values: `pending`, `completed`, `failed`.

```json
{
  "avatar_id": "avatar_123",
  "look_id": "look_456",
  "status": "completed",
  "result": {
    "id": "look_456",
    "avatar_name": "Emma",
    "look_name": "Casual",
    "gender": "female",
    "place": "office",
    "accessories": ["laptop"],
    "action": "working",
    "emotion": "focused",
    "selfie": false,
    "format": "vertical",
    "thumbnail": "https://...",
    "model_available": ["premium", "ultra", "veo-3-fast", "veo-3", "veo-3-lite", "omni-flash", "ora-lite", "ora-standard", "ora-pro", "seedance-2", "seedance-2-fast", "seedance-2-1080p"]
  }
}
```

---

## Media Analysis

See [Analyzing a Media](#analyzing-a-media) for when to use it, the readings, the depths and the costs. [Full docs](https://docs.hoox.video/media-analysis/overview)

### POST /analysis/pricing

Price an analysis before starting it. Free. Same body as `/analysis/start`. [Full docs](https://docs.hoox.video/api-reference/analysis/pricing)

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `media_id` | string | Conditional | An `asset_id` of the library (from `/asset/search`, `/asset/import`, `/asset/status`), or the `media_id` a URL analysis gave. `media_id` **or** `url` |
| `url` | string | Conditional | Public `http(s)` URL of a video, image or audio file. Its type comes from the extension (`mp4`, `mov`, `webm`, `m4v`; `jpg`, `jpeg`, `png`, `webp`, `gif`; `mp3`, `m4a`, `wav`, `aac`, `ogg`); any other is priced as a video |
| `reading` | string | Yes | `question`, `script`, `style`, `full` or `editing` |
| `depth` | string | Conditional | `light`, `medium` or `max`. Required for every reading but `question` |
| `question` | string | Conditional | With `reading: "question"` only: one precise question, 3-500 chars |

Response (200): `{ "estimated_credits": 7.59, "eta_s": 152, "cached": false, "balance": 240.5 }`

`estimated_credits` is `0` for a reading already paid for or already running. `cached: true` when nothing has to run (reading already done, or a question about a media the workspace already has a reading of).

### POST /analysis/start

Start one reading at one depth, in the background. **Debits `estimated_credits` at once -- no confirmation step.** Same body as `/analysis/pricing`. [Full docs](https://docs.hoox.video/api-reference/analysis/start)

Response (201):

```json
{
  "request_id": "6b0680450f42da24c246131b",
  "status": "running",
  "media_id": "6b0680450f42da24c2461250",
  "estimated_credits": 7.59,
  "eta_s": 152
}
```

- `status: "ready"` at once (with `charged_credits`) for a reading already paid for (free; `request_id` is then the request that paid it), a reading already done for another workspace (full price), or a question about a media already analyzed (with `answer`).
- Starting the same reading while it runs joins it: same `request_id`, nothing charged again.
- A `url` is analyzed without being added to the library: `media_id` is absent until the analysis is ready, then given by the status. Import an image or a video with `/asset/import` to keep it.
- A question's `answer`: `{ "question", "answer", "unknown", "evidence": ["S02: ..."], "deeper_reading" }`. When `unknown` is `true`, `deeper_reading` names the reading that could tell.

Errors: `invalid_input`, `invalid_reading` (missing `depth`, bad `question`), `invalid_source` (both or neither of `media_id`/`url`, non-public URL) -- 400; `insufficient_credits` (402, with `required` and `balance`, nothing started); `media_not_found` (404); `unsupported_media`, `unsupported_reading` (a `script` of an image, a `style` of an audio, an `editing` of anything but a video), `media_too_long` (over 10 minutes) -- 422; `analysis_unavailable` (503, nothing charged, retry).

### GET /analysis/status/{request_id}

Follow an analysis. Poll every 10-30s until `status` is `ready` or `failed`. [Full docs](https://docs.hoox.video/api-reference/analysis/status)

```json
{
  "request_id": "6b0680450f42da24c246131b",
  "media_id": "6b0680450f42da24c2461250",
  "reading": "full",
  "depth": "medium",
  "status": "ready",
  "estimated_credits": 7.59,
  "charged_credits": 7.2,
  "ready": true,
  "parts_available": ["overview", "script", "transcription", "sequences", "bounds", "persons", "looks", "places", "product", "audio", "style", "extras"]
}
```

- Statuses: `queued`, `running` (with `step` and `percent`), `ready`, `failed`.
- A failed analysis is not an HTTP error: `200` with `status: "failed"`, `charged_credits: 0` (credits given back) and `error.code`: `ANALYSIS_FAILED`, or `MEDIA_LONGER_THAN_PRICED` (the file was more than 10 % longer than priced and the balance did not cover its real length: add credits and start again).
- For a question, `answer` holds the answer once ready.
- `404 request_not_found` for an unknown `request_id`.

### GET /analysis/{media_id}

Read an analysis. Free, as often as needed. [Full docs](https://docs.hoox.video/api-reference/analysis/read)

**Parts** (`parts`, comma-separated, default `overview`):

| Part | Holds | Given by |
|------|-------|----------|
| `overview` | What the media is, what has been read, the size of each part | always |
| `script` | What is said: text, voice, structure | `script light`, `full light` |
| `transcription` | The speech dated word by word, with the diction | `script light`, `full light` |
| `sequences` | The sequences in order, each with its shot | `full light` |
| `bounds` | The bounds between sequences | `full light` |
| `persons` | The people, or the characters of a stylized picture | `full light` |
| `looks` | Each person's looks: outfit, place, framing | `full medium` |
| `places` | The places | `full light` |
| `product` | The advertised product | `full light` |
| `audio` | Music, voices, voice profile, sound events | `script medium`, `full medium` |
| `style` | Visual family, styles, art direction, measures | `style light` |
| `editing` | Transitions, zooms, captions, overlays, dated to the frame | `editing light` |
| `extras` | Recurring objects, shared takes, other facts | `full medium` |

**Narrowing a read:**

| Param | Description |
|-------|-------------|
| `from` / `to` | Time window in seconds, on the dated parts (`script`, `transcription`, `sequences`, `bounds`, `audio`, `editing`) |
| `<part>.ids` | Only these entries: `sequences.ids=S01,S03`, `persons.ids=P1`, `looks.ids=P1·A`, `places.ids=L1`, `style.ids=da`, `editing.ids=TR3,captions` (max 200) |
| `<part>.from` / `<part>.to` | A time window for this part only |
| `<part>.detail` | `brief`: short view of `sequences`, `transcription` or `editing` |
| `<part>.fields` | On `sequences`, `persons`, `looks`, `places`: only these fields (`sequences.fields=shot.shot_size,motion`) |
| `format` | `json` (default): the document, not paged. `text`: compact text for a language model, paged |
| `budget_tokens` | With `format=text`: about the most tokens per page, 1000-20000 (default 20000) |

Response with `format=json`: `{ "media_id", "parts": { "<part>": {...} | null }, "availability": { "<part>": { "available": true, "tokens", "brief_tokens", "block_tokens" } | { "available": false, "given_by": ["full@medium"] } } }`. A part the workspace cannot read yet is `null`, and `given_by` names the readings that would give it.

Response with `format=text`: `{ "media_id", "text", "next", "next_query" }`. While `next_query` is present, call `GET /analysis/{media_id}?{next_query}` for the next page -- never build `<part>.resume` by hand.

Errors: `invalid_input`, `invalid_parts` (400, the message names the problem; an unknown field lists the part's fields), `media_not_found` (404), `analysis_not_found` (404: no reading of this media yet in the workspace -- a question gives no reading, its answer is in its status).
