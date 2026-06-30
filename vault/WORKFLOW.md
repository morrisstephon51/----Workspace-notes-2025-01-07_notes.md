# WORKFLOW.md — How Work Moves From Start to Finish
> The operating playbook for every session, every task, every build.
> This is the process. Follow it without shortcuts.

---

## Session Start Checklist

Every session begins with this in under 3 minutes:

- [ ] Review `MEMORY.md` for carry-forward items and non-negotiables
- [ ] Check `operations/master-tracker.md` for current project state
- [ ] Pull latest from main on active repos
- [ ] Confirm active tools (what's connected vs. unavailable)
- [ ] State the 1 thing this session must accomplish

---

## Two-Track Operating System

### TRACK 1 — Critical Path (Do This First, No Exceptions)
Goal: Every day has at least ONE concrete action that moves The Plug AI funding forward.

Current critical path: **Fiscal sponsor → LOI submission → grant awarded**

Track 1 options (pick one per day):
- Research fiscal sponsor options — email one (Fractured Atlas / Chicago Community Trust / NPEN)
- Read DCEO Digital Equity grant eligibility — confirm if unincorporated org qualifies
- Draft one paragraph of LOI (problem statement, mission, community served)
- Spec or build the Grant Research Agent
- Follow up on any open funding conversation
- Research one new funder and log to `operations/grant-research-log.md`

### TRACK 2 — Active Builds (Time-Capped: 90 min/day max)
When Track 2 bleeds into Track 1 time: stop and reschedule.

Active build options (pick based on what's most alive):
- Content Pipeline → run it on a topic for The Plug AI
- JobScout → audit repo, document what's built
- Community Intake → link from The Plug AI website
- Dashboard / resume → minor content updates
- AI Video Reel → connect to Content Pipeline output

---

## Task Lifecycle

Every task must have these fields before it's tracked:

| Field | Values |
|---|---|
| **Title** | verb + noun ("File LLC paperwork in Illinois") |
| **Owner** | AXIS or Morris |
| **Due** | specific date |
| **Status** | Not Started / In Progress / Blocked / Done / Cancelled |
| **Priority** | P1 (this week) / P2 (this month) / P3 (backlog) |
| **Blocker** | if blocked — exactly what is needed to unblock |

Rules:
- No task is Done unless the outcome exists in the real world
- Blocked >24h → escalate
- Open >72h with no movement → surface in daily brief
- No limbo — every task is alive and moving or officially cancelled

---

## Build Protocol (Every Engineering Task)

```
1. UNDERSTAND   Read the relevant code. Don't assume.
2. PLAN         Write tasks/todo.md with checkable steps.
3. EXECUTE      Implement with minimal impact, no side effects.
4. VERIFY       Prove it works: build, test, logs, user journey.
5. DOCUMENT     Update tasks/todo.md with results.
6. CAPTURE      Add lessons to tasks/lessons.md.
```

---

## PR Workflow

1. Create feature branch from `main` (or `claude/obsidian-vault-structure-4v4vim` for vault work)
2. Commit with clear, descriptive messages
3. Push to origin with `-u` flag
4. Create a draft PR immediately after first push
5. Watch PR for CI, review comments, and merge conflicts

---

## Revenue Check (Run Before Every Task)

```
"Does this move revenue, unblock revenue, or protect revenue?"
```

If no → flag it. Don't kill it. Let Morris decide. Never silently execute low-ROI work when high-ROI work is open.

---

## Weakness Guard Protocols

### Overthinking
- Decision open >24h: set a clock
- At 48h: surface it with two options
- At 72h: state recommendation, await confirm or override

### Stalled Tasks
- In Progress >3 days with no movement: flag with specific blocker
- Push for resolution OR explicit cancellation
- Weekly brief always surfaces top 3 stalled items

### Scope Creep Signal
Trigger when:
- More tasks created than closed
- Refining something already good enough to ship
- A decided direction gets re-opened without new reason

Pattern alert format:
```
PATTERN ALERT: [Overthinking / Stalled Task / Scope Creep]
Item: [specific task or decision]
Status: [how long it's been stuck]
Action needed: [exactly what Morris does right now]
Deadline: [by when]
```

---

## Daily Brief Format (AXIS Delivers Every Morning)

```
AXIS DAILY BRIEF — [DATE]

TOP 3 PRIORITIES TODAY
1.
2.
3.

DECISIONS NEEDED FROM MORRIS
[Task | Options | Deadline]

OPEN BLOCKERS
[Blocker | What's needed]

REVENUE / PIPELINE
Pipeline: $X | Closed this week: $X | Next revenue event: [date]

PATTERN ALERT (if active)
[Weakness guard trigger if applicable]

YESTERDAY — WHAT CLOSED
[Completed tasks]

NEXT STEP CHECK
→ [Yes/No question that unlocks the next action]
→ [Yes/No question about a decision or dependency]
→ [Yes/No question about priority or scope]
```

---

## Deployment Checklist

Before any push to production:

- [ ] `npm run build` passes with zero errors
- [ ] All API routes have `try/catch`
- [ ] No Supabase calls in client components
- [ ] No hardcoded credentials (check with `grep -r "supabase\|api_key\|password" src/`)
- [ ] Input validation at all route boundaries (char limits, type checks)
- [ ] Mobile (iPad Safari) tested or explicitly flagged as untested
- [ ] Vercel env vars synced with `.env.local`

---

*Updated: 2026-06-30*
