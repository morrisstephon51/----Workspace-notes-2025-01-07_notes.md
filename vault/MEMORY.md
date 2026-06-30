# MEMORY.md — What the Agent Should Remember
> Decisions made, lessons learned, key facts retained.
> Updated after every correction or new pattern. Never compacted — always append.

---

## Key Facts (Always Retain)

- Morris Stephon is the sole founder/operator of The Plug AI
- The Plug AI is unincorporated — NOT a 501(c)(3). Fiscal sponsorship is the unlock for most grants
- BigHeart Health is a SEPARATE entity — never mix assets, contacts, or tasks
- All services must be free tier. No credit cards. No paid APIs (except content-machine which uses Claude API pay-per-use)
- FFmpeg is banned on Vercel — use Canvas + MediaRecorder for browser video assembly

---

## Architecture Decisions (Locked)

| Decision | Reasoning | Date |
|---|---|---|
| App Router only (no /pages) | Next.js 14 standard; pages dir is legacy | Pre-session |
| Supabase server-side only | Security — service role key must not leak to client | Pre-session |
| Groq Llama 3.3 70B for agents | Free tier, fast, sufficient quality | Pre-session |
| Canvas + MediaRecorder for video | FFmpeg too large for Vercel bundle limits | Pre-session |
| Pollinations.ai for images | Always free, no API key required | Pre-session |
| /api/proxy-image with allowlist | SSRF prevention — never open-proxy external URLs | 2026-06-25 |

---

## Lessons Learned

### Security
- **SSRF:** Proxy routes MUST allowlist target hosts (e.g., `pollinations.ai` only). An open proxy allows attackers to use your server to hit internal metadata endpoints.
- **DoS:** Any text input forwarded to an LLM API needs a hard character cap at the route boundary. Without this, an attacker can send massive payloads and drain tokens or crash the instance.
- **metadataBase:** Next.js App Router requires this in `app/layout.tsx` for OG/Twitter card URLs to be absolute. Missing it causes broken social previews silently.

### Deployment
- **Vercel env vars** must be set separately from `.env.local`. Local runs fine, production breaks if you forget to sync them.
- **Supabase RLS:** Never enable RLS without writing the policies first. Enabling without policies locks out ALL access including your own API routes.

### Content & Branding
- **Brand tokens** live in `lib/brand.ts` — never hardcode hex values. Import from there.
- **Contact form flow:** Email failure must never block the DB insert. Fire `sendContactNotification()` non-blocking.

### Workflow
- `/btw` clarity interview prevents scope creep. Trigger it on any task where "done" is fuzzy.
- Plans in `tasks/todo.md` must be checkable steps, not vague bullets. If you can't mark it done definitively, rewrite the step.

---

## Contacts & Accounts

| Contact / Account | Detail |
|---|---|
| Operator email | morrisstephon51@gmail.com |
| Supabase project | the-plug-ai (ID: dyoveisuiynyzurfjjhk, us-east-1) |
| GoDaddy SMTP host | smtpout.secureserver.net, port 587 |
| Groq dashboard | groq.com |
| Vercel team | cam6stef |
| GitHub org | morrisstephon51 |

---

## Morris's Non-Negotiables

- Zero paid services except what's already paid (Canva, Figma, Google Drive)
- BigHeart and Plug AI are completely separate. No exceptions.
- Every task must be provably done — no "it should work"
- Revenue-check every task before executing: does it move, unblock, or protect revenue?
- Fiscal sponsor is Track 1 Priority #1 until confirmed

---

## Decisions Pending From Morris

| Decision | Options | Deadline |
|---|---|---|
| Fiscal sponsor choice | Fractured Atlas vs. Chicago Community Trust vs. NPEN | ASAP — blocks all major grants |
| Axis Kai build timing | Build now vs. park until post-fiscal-sponsor | Before next Track 2 session |
| VendiCause / EmpowerLife docs | Active project / archived / client work? | Clarify ownership |

---

## Morris's Preferences (Observed)

- Prefers direct, blunt communication — lead with result or action, never with context
- Hates filler: "Great question," "Absolutely," "Happy to help" — never say these
- Wants parallel subagent use when tasks are complex or multi-step
- Reviews weekly with `tasks/todo.md` and `tasks/lessons.md`

---

*Append-only. Never delete entries. Last updated: 2026-06-30*
