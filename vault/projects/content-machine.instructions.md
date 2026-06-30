# content-machine.instructions.md — Content Machine
> File-specific rules for morrisstephon51/content-machine.

---

## Overview

**Live URL:** https://content-machine-cam6stef.vercel.app  
**Repo:** morrisstephon51/content-machine  
**Purpose:** Autonomous marketing department. Generates short-form videos and flyers — entirely inside the app, entirely free to run.

---

## Adding a New Remotion Video Composition

1. Create `remotion/compositions/YourComposition.tsx`
2. Use `@remotion/core` hooks: `useCurrentFrame`, `useVideoConfig`, `spring`, `interpolate`
3. Add new VideoFormat type to `types/index.ts`
4. Add composition to `remotion/Root.tsx`
5. Add format metadata to `lib/ai/video-schema.ts` (`FORMAT_META` and `FORMAT_DIMENSIONS`)
6. Add format spec to `lib/ai/prompts.ts` (`FORMAT_SPECS`)
7. Video Studio UI picks up new formats automatically

---

## DoS Guards (Active)

These must not be removed:

| Route | Input | Limit |
|---|---|---|
| `/api/content/generate` | `topic` | 500 chars |
| `/api/content/generate` | `context_content` | 10,000 chars |
| `/api/flyer/generate` | `topic` | 500 chars |
| `/api/agents/repurpose` | `topic` | 500 chars |
| `/api/agents/repurpose` | `source_content` | 10,000 chars |

---

## Key Env Vars

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
ANTHROPIC_API_KEY=
NEXT_PUBLIC_APP_URL=https://content-machine-cam6stef.vercel.app
CRON_SECRET=<openssl rand -hex 32>
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_DRIVE_FOLDER_ID=
CANVA_CLIENT_ID=
CANVA_CLIENT_SECRET=
FIGMA_ACCESS_TOKEN=
FIGMA_FILE_ID=
PEXELS_API_KEY=
PIXABAY_API_KEY=
FREESOUND_CLIENT_ID=
FREESOUND_CLIENT_SECRET=
ELEVENLABS_API_KEY=  # optional
```

---

## Cron Setup

- Provider: cron-job.org (free, 100 jobs)
- URL: `https://content-machine-cam6stef.vercel.app/api/cron/trend-scan`
- Schedule: `0 7 * * *` (7 AM daily)
- Required header: `x-cron-secret: <CRON_SECRET value>`

---

## Supabase Migrations (Run in Order)

```
001_brands.sql
002_content_items.sql
003_calendar_slots.sql
004_performance_data.sql
005_trend_briefs.sql
006_render_jobs.sql
```

---

## Project Structure (Key Paths)

```
app/api/                 — All API routes (content, flyer, render-video, cron)
remotion/compositions/   — 7 video format components
remotion/Root.tsx        — Remotion entry point
lib/ai/                  — Claude integration, prompts, schemas
lib/video/               — Remotion renderer, FFmpeg, voiceover
lib/integrations/        — Canva, Figma, Google Drive clients
supabase/migrations/     — 6 SQL files
scripts/seed.ts          — Demo data seeder (BigHeart Health + The Plug AI)
```

---

*Source: content-machine/README.md | Updated: 2026-06-30*
