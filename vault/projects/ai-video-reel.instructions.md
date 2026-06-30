# ai-video-reel.instructions.md — AI Video Reel Generator
> File-specific rules for morrisstephon51/ai-video-reel-generator.

---

## Overview

**Live URL:** https://ai-video-reel-generator-cam6stef.vercel.app  
**Repo:** morrisstephon51/ai-video-reel-generator  
**Mission:** Fully autonomous content engine. Input: raw idea. Output: real AI-generated video reel with voiceover, reviewed by 6-agent council, ready to publish.  
**Standard:** Zero-tolerance. Every service 100% free.

---

## Stack (Free Only)

| Layer | Tool |
|---|---|
| LLM | Groq Llama 3.3 70B (free tier) |
| Images | Pollinations.ai (always free) |
| Voice | edge-tts (free npm) |
| Video Assembly | Canvas + MediaRecorder (browser) |
| DB + Storage | Supabase (free tier) |
| Hosting + Cron | Vercel (free tier) |

---

## Architecture Rules (HARD)

- **FFmpeg is BANNED on Vercel.** Video assembly = Canvas + MediaRecorder only. FFmpeg bundle is too large for Vercel.
- **Supabase server-side only.** Never call from client components.
- **`/api/proxy-image` with allowlist.** Only `pollinations.ai` is allowed. Any other origin returns 400.
- **DoS guard on LLM routes.** Text input capped at 5,000 chars at every route boundary.
- **iOS Safari:** `-WebkitTextFillColor` required for text visibility in inputs.
- **`metadataBase`** in `app/layout.tsx` for OG/Twitter cards.

---

## API Routes Required

| Route | Purpose |
|---|---|
| `/api/enhance-prompt` | Prompt Intelligence Layer (Groq) |
| `/api/generate-script` | Script + scene generation (Groq) |
| `/api/generate-image` | Pollinations.ai proxy |
| `/api/generate-voice` | edge-tts voiceover (5,000 char limit) |
| `/api/proxy-image` | SSRF-safe image proxy (pollinations.ai allowlist only) |
| `/api/review-agent` | Single agent review call |
| `/api/review-council` | Parallel council aggregation |

---

## DB Schema (Supabase)

```sql
style_profiles, design_system, trend_signals, videos, scenes, voiceovers,
exports, agent_reviews, master_decisions, platform_accounts, scheduled_posts,
post_analytics, topic_bank, error_logs, self_improvements, pending_patches
```

Full schema: see `ai-video-reel-generator/tasks/todo.md`

---

## Fallback Chains

```
Images:  Pollinations.ai → HuggingFace SDXL → text-on-color card
Video:   CogVideoX → AnimateDiff → Ken Burns on images
Voice:   edge-tts → gTTS → silent + captions only
LLM:     Groq Llama 3.3 → Groq Llama 3.1 → Groq Mixtral
```

---

## Build Phases Status

| Phase | Status |
|---|---|
| 1 — Core Pipeline | In Progress |
| 2 — Review Council | Planned |
| 3 — Style Brain + Trends | Planned |
| 4 — Self-Heal Engine | Planned |
| 5 — AI Video Clips | Planned |
| 6 — Social Connections | Planned |
| 7 — Fully Autonomous Loop | Planned |

---

## Next Action

Connect Content Machine output → pipe `video_outputs` into this reel generator.

---

*Source: ai-video-reel-generator/CLAUDE.md + tasks/todo.md | Updated: 2026-06-30*
