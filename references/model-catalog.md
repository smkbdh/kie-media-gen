# KIE.AI Model Catalog — Full Slug Reference

## Image Models

### Flux-2
- `flux-2/pro-text-to-image` — High quality text→image
- `flux-2/flex-text-to-image` — Fast/cheap text→image
- `flux-2/pro-image-to-image` — High quality img→img
- `flux-2/flex-image-to-image` — Fast img→img

### Flux Kontext (editing)
- `flux-kontext/generate-or-edit-image` — Edit images with instructions

### Seedream
- `seedream` — v3.0
- `seedream-v4-text-to-image`
- `seedream-v4-edit`
- `seedream/4-5-text-to-image`
- `seedream/4-5-edit`
- `seedream/5-lite-text-to-image`
- `seedream/5-lite-image-to-image`

### Google / Imagen
- `google/nanobanana2` — Nano Banana 2
- `google/imagen4-fast`
- `google/imagen4-ultra`
- `google/imagen4`
- `google/nano-banana`
- `google/nano-banana-edit`
- `google/pro-image-to-image` — Nano Banana Pro

### GPT Image
- `gpt-image/1-5-text-to-image`
- `gpt-image/1-5-image-to-image`

### Grok Imagine (Images)
- `grok-imagine/text-to-image`
- `grok-imagine/image-to-image`

### Ideogram
- `ideogram/v3-text-to-image`
- `ideogram/v3-edit`
- `ideogram/v3-remix`
- `ideogram/v3-reframe`
- `ideogram/character`
- `ideogram/character-edit`
- `ideogram/character-remix`

### Qwen
- `qwen/text-to-image`
- `qwen/image-to-image`
- `qwen/image-edit`
- `qwen2/image-edit`
- `qwen2/text-to-image`

### Z-Image
- `z-image/z-image`

### Wan (Image)
- `wan/2-7-image`
- `wan/2-7-image-pro`

### Topaz (Enhancement)
- `topaz/image-upscale`

### Recraft
- `recraft/remove-background`
- `recraft/crisp-upscale`

### 4o Image
- `4o-image/generate` — GPT-4o image generation

---

## Video Models

### Kling (Best overall video quality)
- `kling/kling-3-0` ⭐ Latest, best
- `kling/text-to-video` — v2.6
- `kling/image-to-video` — v2.6
- `kling/v25-turbo-text-to-video-pro`
- `kling/v25-turbo-image-to-video-pro`
- `kling/v2-1-master-text-to-video`
- `kling/v2-1-master-image-to-video`
- `kling/v2-1-pro`
- `kling/v2-1-standard`
- `kling/ai-avatar-standard`
- `kling/ai-avatar-pro`
- `kling/motion-control` — v2.6
- `kling/motion-control-v3` — v3.0

### Sora2
- `sora2/text-to-video`
- `sora2/image-to-video`
- `sora2/pro-text-to-video`
- `sora2/pro-image-to-video`
- `sora2/watermark-remover`
- `sora2/characters`
- `sora2/characters-pro`
- `sora2/pro-storyboard`

### Bytedance / Seedance
- `bytedance/seedance-2`
- `bytedance/seedance-2-fast`
- `bytedance/seedance-1-5-pro`
- `bytedance/v1-pro-text-to-video`
- `bytedance/v1-pro-image-to-video`
- `bytedance/v1-pro-fast-image-to-video`
- `bytedance/v1-lite-text-to-video`
- `bytedance/v1-lite-image-to-video`

### Hailuo
- `hailuo/2-3-image-to-video-pro`
- `hailuo/2-3-image-to-video-standard`
- `hailuo/02-text-to-video-pro`
- `hailuo/02-text-to-video-standard`
- `hailuo/02-image-to-video-pro`
- `hailuo/02-image-to-video-standard`

### Wan (Video)
- `wan/2-7-text-to-video`
- `wan/2-7-image-to-video`
- `wan/2-7-videoedit`
- `wan/2-7-r2v`
- `wan/2-6-text-to-video`
- `wan/2-6-image-to-video`
- `wan/2-6-video-to-video`
- `wan/2-6-flash-image-to-video`
- `wan/2-6-flash-video-to-video`
- `wan/2-5-text-to-video`
- `wan/2-5-image-to-video`
- `wan/2-2-a14b-text-to-video-turbo`
- `wan/2-2-a14b-image-to-video-turbo`
- `wan/2-2-a14b-speech-to-video-turbo`
- `wan/2-2-animate-move`
- `wan/2-2-animate-replace`

### Grok Imagine (Video)
- `grok-imagine/text-to-video`
- `grok-imagine/image-to-video`
- `grok-imagine/upscale`
- `grok-imagine/extend`

### Topaz (Video)
- `topaz/video-upscale`

### Infinitalk
- `infinitalk/from-audio` — Talking head from audio

### Runway
- `runway/generate-ai-video`
- `runway/extend-ai-video`
- `runway/aleph-video`

---

## Audio Models (ElevenLabs)
- `elevenlabs/text-to-speech-turbo-2-5` ⭐ Fast TTS
- `elevenlabs/text-to-speech-multilingual-v2`
- `elevenlabs/text-to-dialogue-v3`
- `elevenlabs/speech-to-text`
- `elevenlabs/audio-isolation`
- `elevenlabs/sound-effect-v2`

---

## Music (Suno) — special Suno API endpoints
- `suno/generate-music`
- `suno/extend-music`
- `suno/generate-lyrics`
- `suno/create-music-video`
- Note: Suno uses `/suno-api/` prefix, not `/api/v1/jobs/`

---

## Veo3.1 — special endpoints
Veo3 uses dedicated endpoints: `/veo3-api/generate-veo-3-video`
- `aspect_ratio`: "16:9" | "9:16" | "1:1"
- `duration`: 5 or 8 seconds
- `generate_audio`: true/false

---

## Chat Models (OpenAI-compatible)
- `claude/claude-sonnet-4-6`
- `claude/claude-opus-4-6`
- `claude/claude-haiku-4-5`
- `gpt/gpt-5-2`
- `gpt/gpt-5-4`
- `gemini/gemini-2-5-pro`
- `gemini/gemini-3-pro`
- `gemini/gemini-2-5-flash`
- `gemini/gemini-3-flash`
- `codex/gpt-codex`
