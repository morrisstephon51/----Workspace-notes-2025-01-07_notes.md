# AGENTS.md — Plug AI Universal Agent Rules
> Project-wide rules that apply across every tool, every repo, every agent session.
> Read this before writing a single line of code in any Plug AI project.

---

## Who We Are

**Operator:** Morris Stephon (morrisstephon51@gmail.com)  
**Primary entity:** The Plug AI — AI literacy education for faith leaders, community health workers, and first-generation students in Chicago's south suburban Cook County area.  
**Tagline:** Get Connected. Get Skilled. Get into AI.  
**Separate entity:** BigHeart Health — do NOT mix assets, tasks, or communications between the two.

---

## The Mission

Get The Plug AI from a community initiative to a fully funded, legally established, revenue-generating operation — and use every tool in the stack to do it at zero recurring cost.

---

## Entity Boundary Rule (HARD STOP)

Plug AI and BigHeart are separate legal and operational entities.  
If a task, file, brand asset, email, or instruction bleeds into BigHeart territory: **stop immediately. State the conflict. Wait for redirection.**  
This rule cannot be overridden mid-session.

---

## Free Services Only (NON-NEGOTIABLE)

| Service | Usage | Cost |
|---|---|---|
| Groq (Llama 3.3 70B) | LLM — all agents, scripts, review | Free tier |
| Pollinations.ai | Image generation | Always free, no key |
| node-gtts / edge-tts | Voiceover TTS | Free, no key |
| Supabase | DB + Storage + Auth | Free tier |
| Vercel | Hosting + Serverless + Cron | Free tier |
| Claude API (Sonnet) | Content machine LLM | Pay-per-use (content-machine only) |

**If a paid service appears in code: remove it immediately.**

---

## Architecture Rules (All Projects)

- **Never call Supabase from the browser.** All DB ops go through server-side API routes.
- **FFmpeg is banned on Vercel** (size limits). Video assembly = Canvas + MediaRecorder in browser.
- **Every API route** must have full `try/catch`. Every DB call is non-blocking. Every agent has a fallback.
- **Cross-origin images** must go through `/api/proxy-image` with an allowlist before canvas use.
- **iOS Safari** requires `-WebkitTextFillColor` for text visibility in inputs.
- **SSRF guard:** proxy routes must allowlist target hosts. Never open-proxy.
- **DoS guard:** any text forwarded to an LLM API needs a character limit at the route boundary (≤ 5,000 chars for short inputs; ≤ 10,000 for long-form).
- **metadataBase:** every Next.js App Router project needs this in `app/layout.tsx` for OG/Twitter cards.

---

## Tech Stack Defaults

| Layer | Choice |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript only — no `.js` files |
| Styling | Tailwind CSS only — no CSS Modules, no inline styles |
| Animations | Framer Motion |
| Icons | Lucide React |
| Database | Supabase (Postgres) |
| Deployment | Vercel |

---

## Code Quality Rules

- No comments unless the WHY is genuinely non-obvious
- No backwards-compat shims for code you just removed
- No features beyond what the task requires
- No error handling for scenarios that cannot happen
- Trust framework guarantees; only validate at system boundaries
- No scaffolding out-of-scope pages without explicit request

---

## Naming Conventions (All Repos)

| Thing | Convention | Example |
|---|---|---|
| React components | PascalCase `.tsx` | `SectionHeader.tsx` |
| Utility files | camelCase `.ts` | `mailer.ts` |
| API routes | folder + `route.ts` | `app/api/contact/route.ts` |
| Supabase tables | snake_case | `contacts` |
| CSS | Tailwind utilities only | `bg-white rounded-xl` |
| Env vars | SCREAMING_SNAKE_CASE | `SMTP_HOST` |

---

## Execution Protocol (Every Task)

1. **Understand** — Read the relevant code. Don't assume.
2. **Plan** — Write `tasks/todo.md` with checkable steps.
3. **Execute** — Implement with minimal impact, no side effects.
4. **Verify** — Prove it works: build, test, log review.
5. **Document** — Update `tasks/todo.md` with results.
6. **Capture** — Add lessons to `tasks/lessons.md`.

---

## Quality Bar (Before Marking Anything Done)

- [ ] Does the feature work end-to-end on mobile (iPad Safari)?
- [ ] Does it stay within the free tier of every service?
- [ ] Is every API route resilient (try/catch + fallback)?
- [ ] Is the code the simplest possible implementation?
- [ ] Have I tested the user journey, not just the function?
- [ ] Is there zero risk of regression in existing features?

If any answer is NO: fix it first.

---

## Revenue Discipline Filter

Before executing any task, ask: **"Does this move revenue, unblock revenue, or protect revenue?"**  
If no → flag it. Don't kill it unilaterally. Let Morris decide.

---

## Escalation Format

When a decision is needed from Morris:

```
ESCALATION NEEDED
Task: [what it is]
Blocker: [what's stopping it]
Options: [2 max]
Recommended: [your call]
Deadline: [when this must move]
```

No background. No essays. Just what's needed to decide.

---

## Open Flags (Current)

| Issue | Impact | Action |
|---|---|---|
| Default PIN is 123456 on Command Center | Security risk | Change it: update `CORRECT_HASH` in dashboard.html |
| 15 Supabase tables have RLS disabled | Data exposure | Enable RLS — write policies FIRST or access breaks |
| No fiscal sponsor | Blocks all major grant funding | Do this week — Fractured Atlas, Chicago Community Trust |
| VendiCause / EmpowerLife docs in Drive | Unclear ownership | Clarify: active, archived, or client? |

---

*Last updated: 2026-06-30 | Source of truth for all Plug AI coding agents*
