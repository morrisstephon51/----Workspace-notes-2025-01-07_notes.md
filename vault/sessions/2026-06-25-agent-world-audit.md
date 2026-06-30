---
date: 2026-06-25
tags: [session-log, plug-ai, dev, security]
status: shipped
---

# Session — 2026-06-25 | Full Repo Audit + Agent World + Security Fixes

## What Shipped

### 1. Agent World — Gamified Agent Dashboard
**Repo:** studious-umbrella → `agent-world/index.html`  
**Live:** https://agent-world-cam6stef.vercel.app  
**Branch alias:** https://agent-world-git-main-cam6stef.vercel.app

Sims-style single-file React 18 app (CDN + Babel, no build step). 8 agents as animated characters:
- Plumbob, thought bubbles, walk/think/sleep CSS animations
- XP/level system (400 XP per level), isometric grid floor
- Sliding detail panel + XP leaderboard
- **Agents:** AXIS, CONTENT, GRANT, CAREER, ENROLLMENT, VIDEO, ARCHITECT, COMMUNITY

Auto-redeploys on every push to `studious-umbrella` main.

---

### 2. Security Fixes — AI Video Reel Generator
**Repo:** ai-video-reel-generator | **Status:** Merged to main

| File | Fix |
|---|---|
| `src/app/api/proxy-image/route.ts` | SSRF — added `pollinations.ai` allowlist; any other URL returns 400 |
| `src/app/api/generate-voice/route.ts` | DoS — capped text input at 5,000 chars |

---

### 3. Contact Form Backend — psychic-bassoon (The Plug AI Website)
**Repo:** psychic-bassoon | **Status:** Merged to main  
**Live:** https://psychic-bassoon-cam6stef.vercel.app

| Change | Detail |
|---|---|
| `app/api/contact/route.ts` | New — validates 6 fields, inserts to Supabase, fires non-blocking email |
| `lib/supabase/server.ts` | New — service role client (server-side only) |
| `lib/mailer.ts` | New — Nodemailer with GoDaddy SMTP |
| `app/contact/page.tsx` | Added phone + zip_code fields, async submit, loading/error states |
| `app/layout.tsx` | Added `metadataBase` to fix OG/Twitter cards |
| `AGENTS.md` | Merged spec — updated to reflect real App Router + Tailwind stack |

**Supabase project:** the-plug-ai (ID: `dyoveisuiynyzurfjjhk`, region: `us-east-1`)

**Env vars still needed in Vercel:**
```
NEXT_PUBLIC_SUPABASE_URL=https://dyoveisuiynyzurfjjhk.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
SMTP_HOST=smtpout.secureserver.net
SMTP_PORT=587
SMTP_USER=<GoDaddy email>
SMTP_PASS=<GoDaddy password>
SMTP_FROM=<sender address>
SMTP_TO=morrisstephon51@gmail.com
```

---

### 4. DoS Guards + metadataBase — content-machine
**Repo:** content-machine | **Status:** Merged to main

| File | Fix |
|---|---|
| `app/layout.tsx` | Added `metadataBase` using `NEXT_PUBLIC_APP_URL` |
| `app/api/content/generate/route.ts` | topic ≤ 500 chars, context_content ≤ 10,000 chars |
| `app/api/flyer/generate/route.ts` | topic ≤ 500 chars |
| `app/api/agents/repurpose/route.ts` | topic ≤ 500 chars, source_content ≤ 10,000 chars |

---

### 5. Sitemap + robots.txt — psychic-bassoon
**Repo:** psychic-bassoon | **Status:** Merged to main

- `app/sitemap.ts` → serves `/sitemap.xml` with all 7 public routes
- `app/robots.ts` → serves `/robots.txt`, allows crawlers, blocks `/api/`

**Routes:** `/`, `/about`, `/community`, `/learn`, `/resources`, `/workshops`, `/contact`

---

### 6. /btw Clarity Interview Skill
**File:** `~/.claude/commands/btw.md` (global Claude Code skill)  
Auto-triggers on fuzzy tasks. Asks 4 questions → 3-line brief → execute.

---

## Live URLs — All Deployed

| Project | URL |
|---|---|
| Agent World | https://agent-world-cam6stef.vercel.app |
| The Plug AI | https://psychic-bassoon-cam6stef.vercel.app |
| Content Machine | https://content-machine-cam6stef.vercel.app |
| AI Video Reel Generator | https://ai-video-reel-generator-cam6stef.vercel.app |
| Stefan Portfolio | https://stefan-portfolio-cam6stef.vercel.app |
| Community Intake Routing | https://community-intake-routing-cam6stef.vercel.app |

---

## Repos Audited — No Issues Found

| Repo | Notes |
|---|---|
| psychic-octo-engine | Architect Agent HTML app — frontend only, no backend |
| aeos | AXIS system prompt doc only |
| agent-ii | Python grant scraper CLI — solid, no web surface |
| enrollment_funnel_agent | TS analytics CLI (BigHeart) — solid |
| -community_intake_routing | Node intake router — has proper input validation |
| agent_i_content | TS content pipeline agent — CLI only |
| link-in-bio, link-inbio | Old HTML learning repos |
| stefan-portfolio | Empty |
| stefan_portfolio, -portfolio | HTML/static portfolios, no backend |
| scrimba-workouts, skills-introduction-to-git, desktop-tutorial | Learning/tutorial repos |

---

## Security Patterns Fixed This Session (Added to MEMORY.md)

```
SSRF        — proxy routes must allowlist target hosts, never open-proxy
DoS         — any text forwarded to LLM API needs a char limit at route boundary
metadataBase — Next.js App Router needs this for OG/Twitter card URLs to be absolute
```

---

## Open Items Carried Forward

- [ ] Add Vercel env vars for psychic-bassoon (see section 3 above)
- [ ] Connect custom domain → Vercel for psychic-bassoon
- [ ] Submit sitemap to Google Search Console
