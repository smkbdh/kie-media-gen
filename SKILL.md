---
name: kie-media-gen
description: >
  Generate images, videos, and audio using KIE.AI API (kie.ai). Use this skill whenever the user
  asks to generate an image, create a video, animate something, produce audio, upscale media,
  remove backgrounds, or use any AI media model — Flux, Kling, Sora, Veo, Imagen, Ideogram,
  Wan, Hailuo, Suno, ElevenLabs, GPT Image, etc. Trigger on phrases like: "сгенерируй картинку",
  "сделай видео", "анимируй", "upscale image", "generate with Kling", "create video from image",
  "make image", "draw", "render", "Veo3 video", "flux image". Also trigger when user provides
  a prompt and asks Claude to generate or visualize it. This skill covers the full async
  workflow: submit task → poll → return result URL.
---

# KIE.AI Media Generation Skill

Single unified skill for all media generation via KIE.AI API.

## API Basics

**Base URL:** `https://api.kie.ai`  
**Auth header:** `Authorization: Bearer {API_KEY}`  
**Content-Type:** `application/json`

**API key storage:** Read from `KIE_API_KEY` environment variable, or ask the user to provide it.
Never hardcode the key. In Claude Code: `export KIE_API_KEY=your_key_here`

**Two-step flow (all models are async):**
1. POST `/api/v1/jobs/createTask` → get `taskId`
2. GET `/api/v1/jobs/recordInfo?taskId={taskId}` → poll until `state === "success"`

**Task states:** `waiting` → `queuing` → `generating` → `success` / `fail`

**Polling strategy:** Wait 3s, then poll every 5s. Timeout after 10 min.
Image tasks: usually 10–30s. Video tasks: 1–5 min.

---

## Model Selection Guide

When the user doesn't specify a model, pick the best default:

| Request type | Default model | Notes |
|---|---|---|
| Text → Image (quality) | `flux-2/pro-text-to-image` | Best photorealism |
| Text → Image (fast) | `flux-2/flex-text-to-image` | Cheaper, faster |
| Image → Image | `flux-2/pro-image-to-image` | Style transfer |
| Text → Video | `kling/kling-3-0` | Top video model |
| Image → Video | `kling/image-to-video` | Animate image |
| Veo3 video | `veo3` | See Veo3 section below |
| Image upscale | `topaz/image-upscale` | |
| Remove BG | `recraft/remove-background` | |
| Audio/TTS | `elevenlabs/text-to-speech-turbo-2-5` | |
| Music | `suno` | See Suno section |
| GPT image | `gpt-image/1-5-text-to-image` | |
| Ideogram | `ideogram/v3-text-to-image` | Text in images |

For specific model requests (e.g. "Kling 2.6", "Imagen4", "Wan 2.7"), use exact model slug.
See `references/model-catalog.md` for full list of model slugs.

---

## Core Request Templates

### Image Generation (Text to Image)

```bash
POST https://api.kie.ai/api/v1/jobs/createTask
Authorization: Bearer {KEY}
Content-Type: application/json

{
  "model": "flux-2/pro-text-to-image",
  "input": {
    "prompt": "...",
    "aspect_ratio": "1:1",   // "1:1" | "16:9" | "9:16" | "4:3" | "3:2"
    "resolution": "1K",       // "1K" | "2K" | "4K"
    "nsfw_checker": false
  }
}
```

### Image Generation (Image to Image)

```bash
{
  "model": "flux-2/pro-image-to-image",
  "input": {
    "prompt": "...",
    "image_url": "https://...",
    "strength": 0.75          // 0.0–1.0, how much to change
  }
}
```

### Video Generation (Text to Video)

```bash
{
  "model": "kling/kling-3-0",
  "input": {
    "prompt": "...",
    "negative_prompt": "",
    "aspect_ratio": "16:9",   // "16:9" | "9:16" | "1:1"
    "duration": "5",          // "5" | "10" (seconds)
    "mode": "std"             // "std" | "pro"
  }
}
```

### Video Generation (Image to Video)

```bash
{
  "model": "kling/image-to-video",
  "input": {
    "prompt": "...",
    "image_url": "https://...",
    "duration": "5",
    "mode": "std"
  }
}
```

### Poll for Result

```bash
GET https://api.kie.ai/api/v1/jobs/recordInfo?taskId={taskId}
Authorization: Bearer {KEY}
```

Response when done:
```json
{
  "code": 200,
  "data": {
    "state": "success",
    "resultJson": "{\"resultUrls\":[\"https://cdn.kie.ai/...\"]}"
  }
}
```

Extract URLs: `JSON.parse(data.resultJson).resultUrls`

---

## Veo3.1 API (special endpoints)

Veo3 uses different endpoints:

```bash
# Submit
POST https://api.kie.ai/veo3-api/generate-veo-3-video
{
  "prompt": "...",
  "aspect_ratio": "16:9",
  "duration": 8,
  "generate_audio": true
}

# Get result (1080p)
GET https://api.kie.ai/veo3-api/get-veo-3-1080-p-video?taskId={taskId}
```

---

## Execution Pattern (in Claude.ai)

When user requests media generation:

1. **Confirm model and prompt** — if unclear, ask briefly
2. **Call API via bash_tool** using curl or python requests
3. **Poll** with sleep loop until `state === "success"` or `"fail"`
4. **Return** the result URL to the user with context

### Python snippet (use in bash_tool)

```python
import requests, time, json, os

API_KEY = os.environ.get("KIE_API_KEY")  # export KIE_API_KEY=your_key_here
if not API_KEY:
    raise ValueError("KIE_API_KEY environment variable not set")

BASE = "https://api.kie.ai"
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

# 1. Submit task
payload = {
    "model": "flux-2/pro-text-to-image",
    "input": {
        "prompt": "A cyberpunk monk in gold and black, Phuket at night",
        "aspect_ratio": "1:1",
        "resolution": "1K"
    }
}
r = requests.post(f"{BASE}/api/v1/jobs/createTask", headers=HEADERS, json=payload)
task_id = r.json()["data"]["taskId"]
print(f"Task created: {task_id}")

# 2. Poll
for _ in range(120):
    time.sleep(5)
    r = requests.get(f"{BASE}/api/v1/jobs/recordInfo", headers=HEADERS, params={"taskId": task_id})
    d = r.json()["data"]
    print(f"State: {d['state']}")
    if d["state"] == "success":
        urls = json.loads(d["resultJson"])["resultUrls"]
        print("Result URLs:", urls)
        break
    elif d["state"] == "fail":
        print("Failed:", d.get("failMsg"))
        break
```

---

## Error Handling

| Code | Meaning | Fix |
|---|---|---|
| 401 | Bad API key | Check key |
| 429 | Rate limit | Wait and retry |
| 400 | Bad params | Check model + input fields |
| fail state | Generation failed | Check `failMsg`, retry with different params |

**Important:** Generated media URLs expire after **14 days**. Tell user to save results.

---

## Claude Code Usage

For Claude Code (terminal), same pattern — use the Python snippet above.
Set your key before running: `export KIE_API_KEY=your_key_here`

Get your API key at: https://kie.ai/api-key

Install if needed: `pip install requests`

---

## References

- `references/model-catalog.md` — Full list of all model slugs
- Full docs: https://docs.kie.ai
- Pricing: https://kie.ai/pricing
- Logs: https://kie.ai/logs
