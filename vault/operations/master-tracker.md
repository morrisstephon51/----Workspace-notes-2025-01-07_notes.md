# Master Project Tracker — Stephon Morris / The Plug AI
*Last updated: 2026-06-30 | Source of truth for all active builds*
*Sync weekly. Use the daily template to move it forward one action at a time.*

---

## TRACK 1 — Critical Path: The Plug AI Funding

> **Definition of Done:** The Plug AI has at least one active grant awarded OR a fiscal sponsor confirmed, enabling paid programming, paid staff time, and community impact at scale.

### Next 3 Milestones
1. **Fiscal Sponsor confirmed** — Required before most grants can be applied for. Target: 30 days.
2. **First LOI submitted** — DCEO Digital Equity Capacity or Cook County IMPACT. Target: 45 days.
3. **Grant Research Agent live** — Automates discovery + tracking so no deadline is missed. Target: 21 days.

---

### Funding Pipeline

| Opportunity | Funder | Amount | Status | Next Action | Blocking |
|---|---|---|---|---|---|
| IL Digital Equity Capacity Kickstarter | DCEO | $30K–$300K | Researched | Confirm eligibility for unincorporated orgs | Fiscal sponsor likely required |
| Digital Equity Grants (small) | DCEO | $150–$2,500 | Researched | Easiest entry point — check eligibility | Possibly none |
| Digital Equity IMPACT Small Grants | Cook County / City Bureau | TBD | Researched | Visit site — check current cycle | Cook County focus |
| IL Workforce Development Innovation | DCEO | Varies | Researched | Review: veterans, youth, special populations | Unclear without 501c3 |
| Kresge Foundation LOI | Kresge ($4B) | $100K+ | On radar | NOT YET — build track record first (6–12 months) | Need 501c3 or fiscal sponsor |
| Humanity AI Coalition | MacArthur/Ford/Mozilla/Kapor | $500M pool | On radar | Watch for 2026 grant cycles | Competitive |
| Fiscal Sponsorship | Fractured Atlas, Chicago Community Trust, NPEN | N/A | NOT STARTED | Apply to one this week | **THIS IS THE UNLOCK** |

---

### Grant Research Agent (Track 1 Build)

| Field | Value |
|---|---|
| Status | Not built |
| Purpose | Auto-discovers grants, logs deadlines to Supabase, sends weekly digest |
| Stack | Claude API + Granted MCP + Supabase |
| Next action | Spec the agent: inputs (keywords, org type, state), outputs (Supabase `grants` table + email digest) |
| Blocks | Nothing — can build now |
| Target | 21 days |

---

## TRACK 2 — Active Builds (90 min/day cap)

> When Track 2 bleeds into Track 1 time: stop and reschedule.

| Project | URL | Status | Next Action |
|---|---|---|---|
| The Plug AI Website | https://psychic-bassoon-cam6stef.vercel.app | Live | Add enrollment form → links to community-intake-routing |
| Content Pipeline Agent | https://content-machine-cam6stef.vercel.app | Live | Run weekly for Plug AI content; set recurring topic queue |
| AI Video Reel Generator | https://ai-video-reel-generator-cam6stef.vercel.app | Live | Connect to Content Pipeline output |
| Community Intake & Routing | https://community-intake-routing-cam6stef.vercel.app | Live | Link from Plug AI website as enrollment entry point |
| JobScout | (no URL) | Exists — status unclear | Audit repo — is there a working agent? What's built? |
| Enrollment Funnel Agent (BigHeart) | (no URL) | Exists — status unclear | Audit repo — check if deployed |
| Axis Kai (Ops Manager) | Google Drive spec | Doc exists, not built | Decide: build now or park until post-fiscal-sponsor? |

---

## DONE — Deployed & Maintained

| Project | URL | Notes |
|---|---|---|
| Agent World | https://agent-world-cam6stef.vercel.app | Sims-style agent dashboard, live |
| Link-in-Bio | https://morrisstephon51.github.io/Link-inbio | All links fixed |
| Command Center | https://morrisstephon51.github.io/Link-inbio/dashboard.html | PIN protected |
| Living Resume | https://morrisstephon51.github.io/Link-inbio/resume.html | Print-to-PDF |
| Stefan Portfolio | https://stefan-portfolio-cam6stef.vercel.app | Live |
| BigHeart Deliverables | Google Drive | Church campaign bible, provider guide, email sig, QR tracker |
| CES Knowledge Base | Google Drive | Knowledge base + slides — program complete |
| LinkedIn 30-Day Post Plan | Google Drive | Content calendar exists |

---

## Open Flags (Security + Blockers)

| Issue | Impact | Action |
|---|---|---|
| Default PIN 123456 on Command Center | Security risk | Change CORRECT_HASH in dashboard.html |
| 15 Supabase tables have RLS disabled | Data exposure | Enable RLS — write policies FIRST |
| No fiscal sponsor | Blocks all major funding | Do this week |
| VendiCause / EmpowerLife docs in Drive | Separate project? | Clarify ownership |
| Psychic-bassoon Vercel env vars not set | Contact form broken in production | Add SUPABASE + SMTP vars to Vercel |
