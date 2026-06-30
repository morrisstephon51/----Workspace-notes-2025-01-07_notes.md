# content-creation.SKILL.md — Autonomous Content Creation
> Repeatable ability: generate AI social content (posts, video reels, flyers).
> Two tools in the stack: Content Machine (post generation) and AI Video Reel Generator (video).

---

## Tool 1 — Content Machine

**URL:** https://content-machine-cam6stef.vercel.app  
**Repo:** morrisstephon51/content-machine  
**Purpose:** Generate IG/TikTok/FB/YT posts from a topic via Claude API → Supabase

### How to Run Content Machine

1. Open the dashboard at the live URL
2. Go to **Video Studio** or **Flyer Studio**
3. Enter a topic or paste a URL / document / event
4. Claude generates `VideoSceneData` JSON → Remotion preview
5. Approve the preview → voiceover captures via Web Speech API
6. Renders to MP4 → stores in Google Drive + Supabase DB

### Content Machine Architecture

```
User Input (topic / URL / event)
    ↓ Claude API (claude-sonnet-4-6)
    ↓ VideoSceneData JSON
    ↓ Remotion Player (live preview)
    ↓ Web Speech API (voiceover capture)
    ↓ Supabase Storage (temp audio)
    ↓ Remotion Renderer (server-side MP4)
    ↓ FFmpeg WASM (mix audio + music)
    ↓ Google Drive (final MP4)
    ↓ Supabase DB (metadata + links)
```

### Brand Vault Configuration (Critical)

Every Claude API call injects the full Brand Vault as system prompt prefix. Get these right:

- **Voice Descriptors** — 4–6 specific adjectives. "warm, faith-informed, compassionate" > "nice, good"
- **Tone Sliders** — Plug AI: casual (20/100), playful (65/100)
- **Content Pillars** — AI literacy, digital access, workforce readiness, community programs, founder story
- **Sample Approved Posts** — paste 2–3 best performers. Claude matches that style.
- **Banned Words** — hard stops Claude will never use (see `anti_ai_writing_instructions.md`)

### Cron (Daily Trend Agent)

Runs at 7AM daily via cron-job.org → calls `/api/cron/trend-scan`  
Requires `x-cron-secret` header matching `CRON_SECRET` env var.

---

## Tool 2 — AI Video Reel Generator

**URL:** https://ai-video-reel-generator-cam6stef.vercel.app  
**Repo:** morrisstephon51/ai-video-reel-generator  
**Purpose:** Fully autonomous reel: idea → script → images → voiceover → video assembly → agent review → publish

### Generation Pipeline

```
User Idea / Cron Trigger
    ↓ Prompt Intelligence Layer (Groq) — enhance idea with trend signals + brand style
    ↓ Script + Scene Generation (Groq Llama 3.3 70B)
    ↓ Image Generation (Pollinations.ai — always free)
    ↓ Voiceover (edge-tts — free)
    ↓ Video Assembly (Canvas + MediaRecorder in browser)
    ↓ Multi-Agent Review Council (6 agents in parallel)
    ↓ Decision: Approve / Revise / Regenerate
    ↓ Publish to social platforms
```

### Free Stack

| Layer | Tool |
|---|---|
| LLM | Groq Llama 3.3 70B (free tier) |
| Images | Pollinations.ai (always free) |
| Voice | edge-tts (free npm) |
| Video | Canvas + MediaRecorder (browser) |
| Storage | Supabase (free tier) |
| Hosting | Vercel (free tier) |

### Architecture Rules for This Repo

- **FFmpeg is BANNED** on Vercel. Video = Canvas + MediaRecorder only.
- Cross-origin images go through `/api/proxy-image` with `pollinations.ai` allowlist
- Text inputs to LLM API capped at 5,000 chars (DoS guard)

### Build Phases

| Phase | Status | Description |
|---|---|---|
| 1 — Core Pipeline | In Progress | Scaffold, DB, prompt enhancement, generation, storage |
| 2 — Review Council | Planned | 6-agent parallel review with approve/revise/regenerate |
| 3 — Style Brain + Trends | Planned | Brand style profile, Google Trends RSS cron |
| 4 — Self-Heal Engine | Planned | Global error boundary, fallback chains, auto-patch |
| 5 — AI Video Clips | Planned | CogVideoX, caption burn-in, platform exports |
| 6 — Social Connections | Planned | OAuth all 6 platforms, platform-specific adapters |
| 7 — Fully Autonomous Loop | Planned | Vercel Cron, analytics ingestion, Style Brain reinforcement |

---

## Weekly Content Workflow

1. Run Content Machine on 1–2 Plug AI topics (90 min Track 2 window)
2. Approve or edit the generated posts
3. Save approved posts as Sample Approved Posts in Brand Vault (improves future output)
4. Schedule via content calendar in Content Machine dashboard

---

*Repos: content-machine, ai-video-reel-generator*
