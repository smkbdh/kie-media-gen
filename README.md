# kie-media-gen — Claude Skill for KIE.AI

A Claude Code skill that enables AI media generation (images, videos, audio) via the [KIE.AI](https://kie.ai) API.

## What it does

Trigger this skill by asking Claude to generate any kind of media:

- 🖼️ **Images** — Flux, Imagen4, Ideogram, GPT Image, Grok, Qwen, Seedream...
- 🎬 **Videos** — Kling 3.0, Sora2, Veo3, Wan, Hailuo, Bytedance Seedance...
- 🔊 **Audio/TTS** — ElevenLabs (TTS, speech-to-text, audio isolation)
- 🎵 **Music** — Suno (generation, lyrics, music video)
- 🔧 **Tools** — Topaz upscale, Recraft remove background

**50+ models** accessible through one unified async API.

## Install

```bash
# Clone or download the skill folder
git clone https://github.com/your-username/kie-media-gen

# Copy to your Claude skills directory
cp -r kie-media-gen ~/.claude/skills/
```

Or install the `.skill` file directly in Claude Code.

## Setup

Get your API key at [kie.ai/api-key](https://kie.ai/api-key), then:

```bash
export KIE_API_KEY=your_key_here
```

Add to `~/.bashrc` or `~/.zshrc` to persist.

## Usage examples

```
Generate an image: cyberpunk monk in gold robe, Phuket night market
```

```
Create a 5-second video with Kling 3.0: lotus flower blooming in slow motion
```

```
Animate this image with Wan 2.7
```

```
Upscale this image with Topaz
```

```
Remove background from this photo
```

## How it works

KIE.AI uses an async task model:
1. POST to `/api/v1/jobs/createTask` → get `taskId`
2. Poll `/api/v1/jobs/recordInfo?taskId=...` until `state === "success"`
3. Get result URLs from `resultJson`

The skill handles this loop automatically.

## Pricing

KIE.AI is ~30–80% cheaper than official APIs. See [kie.ai/pricing](https://kie.ai/pricing).

## References

- [KIE.AI Docs](https://docs.kie.ai)
- [Model Market](https://kie.ai/market)
- [Task Logs](https://kie.ai/logs)

---

Built for [Buddah AI](https://t.me/buddah_ai) — AI без воды.
