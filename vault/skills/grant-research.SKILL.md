# grant-research.SKILL.md — Grant Research + LOI Writing
> Repeatable ability: find grants, assess fit, track deadlines, draft LOIs.
> Primary tool: Granted MCP + research agents.

---

## Context

The Plug AI is currently an **unincorporated community initiative** — not a 501(c)(3).  
This blocks most foundation grants. **Fiscal sponsorship is the unlock.**

Do the fiscal sponsor step first. Everything else is blocked without it.

---

## Step 1 — Secure Fiscal Sponsor (FIRST)

Research and apply to one of these this week:

| Sponsor | Fee | Notes |
|---|---|---|
| Fractured Atlas | ~7% | Arts/community orgs, fast process |
| Chicago Community Trust | TBD | Local to Chicago, may have fiscal sponsorship |
| NPEN | Check | Nonprofit professional union |
| Tides Foundation | ~8% | National, strong track record |
| Community Shares of Illinois | TBD | Illinois-specific |

**Action:** Email one today. Start Fractured Atlas — fastest process for community initiatives.

---

## Step 2 — Search for Grants

### Using Granted MCP

```
search_grants(keywords: "digital equity AI literacy community Illinois")
search_grants(keywords: "workforce development youth technology underserved")
search_funders(keywords: "tech equity Chicago community")
```

### Manual Sources

- DCEO Illinois: https://dceo.illinois.gov/aboutdceo/grantopportunities.html
- Cook County Digital Equity: https://digitalequity.cookcountyil.gov/our-work/grants-and-grantees
- Kresge Foundation: https://www.kresge.org (after track record built)
- MacArthur Foundation: https://www.macfound.org
- Kapor Foundation: Monitor for 2026 Humanity AI grant cycle

---

## Step 3 — Assess Fit

Score each grant 1–99 on:
- **Geographic match** — Illinois / Cook County / Chicago south suburbs
- **Org type** — can unincorporated orgs apply? or need fiscal sponsor / 501c3?
- **Mission match** — AI literacy, digital equity, workforce development, underserved communities
- **Size match** — early-stage org, first grant, community initiative
- **Veteran angle** — U.S. Army veteran status + underserved community = strong fit narrative

---

## Step 4 — Log to Grant Research Log

Update `operations/grant-research-log.md` with:
- Funder name, amount range, fit score
- Eligibility notes (fiscal sponsor required?)
- Application URL and deadline
- Status and next action

---

## Step 5 — Draft LOI

Standard LOI structure for The Plug AI:

**Problem statement (1 paragraph):**
> Chicago's south suburban communities — faith congregations, community health networks, first-generation students — are entering an AI-powered economy without the foundational knowledge to participate in it or protect themselves from its harms. The gap is growing.

**Mission (1 sentence):**
> The Plug AI provides free, accessible AI literacy education to faith leaders, community health workers, and first-generation students in Cook County's south suburbs.

**Community served:**
> Underserved residents of Cook County south suburbs; first-generation students; faith-based community networks; healthcare workers without tech backgrounds

**Program description:**
> Free in-person workshops, hands-on AI tool training, and peer learning cohorts — all designed for learners with no technical background.

**Organizational credibility:**
> Founded by U.S. Army veteran and current CS student Stephon Morris; track record in community education, AI-assisted curriculum development, and digital equity advocacy.

**Ask:**
> [Amount] over [timeframe] to fund [specific activities]

---

## Active Grant Pipeline

| Grant | Funder | Amount | Status | Next Action |
|---|---|---|---|---|
| IL Digital Equity Capacity Kickstarter | DCEO | $30K–$300K | Researched | Confirm eligibility for unincorporated orgs |
| Digital Equity IMPACT Small Grants | Cook County | TBD | Researched | Check current cycle dates |
| DCEO Digital Equity (small) | DCEO | $150–$2,500 | Researched | Easiest entry point — confirm eligibility |
| IL Workforce Development | DCEO | Varies | Researched | Review veteran/youth special populations fit |
| Kresge Foundation | Kresge | $100K+ | On radar | Build track record first — 6–12 months |
| Humanity AI Coalition | MacArthur/Ford/Mozilla/Kapor | Pool | On radar | Watch for 2026 open cycle |

---

## Grant Research Agent (To Build)

**Purpose:** Auto-discovers grants, logs deadlines to Supabase, sends weekly digest  
**Stack:** Claude API + Granted MCP + Supabase  
**Status:** Not built — can start now  
**Schema:** `grants` table (id, funder, amount_min, amount_max, deadline, fit_score, status, next_action, url, notes)

---

*Update operations/grant-research-log.md after each research session*
