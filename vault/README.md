# Plug AI Master Vault
*Obsidian knowledge base — every instruction, rule, memory, and workflow in one place.*  
*Operator: Stephon Morris | morrisstephon51@gmail.com | Updated: 2026-06-30*

---

## What Lives Here

This vault separates concerns so nothing becomes one long dump file.

| File | Purpose | Use When |
|---|---|---|
| **AGENTS.md** | Project-wide rules for ALL coding agents | Any agent in any repo |
| **CLAUDE.md** | Claude Code memory, session context, live URLs | Claude Code sessions |
| **MEMORY.md** | Decisions, lessons, key facts to retain | Append after any correction or new pattern |
| **WORKFLOW.md** | How work moves from start to finish | Starting a session or a new task |
| **anti_ai_writing_instructions.md** | Writing voice guardrail | Any content generated for The Plug AI |

---

## Specialist Files

### design/
| File | Purpose |
|---|---|
| `DESIGN.md` | Brand tokens, UI rules, platform specs, design system |

### skills/
| File | Purpose |
|---|---|
| `job-scan.SKILL.md` | /scan — job search, scoring, cover letter |
| `content-creation.SKILL.md` | Content Machine + AI Video Reel Generator workflows |
| `grant-research.SKILL.md` | Grant search, assessment, LOI writing |
| `btw-clarity.SKILL.md` | /btw — scope clarification before any fuzzy task |

### agents/
| File | Purpose |
|---|---|
| `axis.agent.md` | AXIS — Executive Assistant + Ops Lead spec |
| `video-review-council.agent.md` | 6-agent content review council |
| `agent-world.agent.md` | Gamified agent dashboard |

### prompts/
| File | Purpose |
|---|---|
| `daily-brief.prompt.md` | AXIS morning brief format |
| `escalation.prompt.md` | Escalation, revenue check, pattern alert formats |

### projects/ (repo-specific instructions)
| File | Repo |
|---|---|
| `plug-ai-website.instructions.md` | psychic-bassoon |
| `ai-video-reel.instructions.md` | ai-video-reel-generator |
| `content-machine.instructions.md` | content-machine |
| `job-scanner.instructions.md` | job_opportunity_scanner |

### operations/
| File | Purpose |
|---|---|
| `master-tracker.md` | All active projects, funding pipeline, open flags |
| `grant-research-log.md` | Every grant found, fit scores, deadlines, status |
| `daily-template.md` | Morning check-in template (Track 1 + Track 2) |

### sessions/
| File | What Shipped |
|---|---|
| `2026-06-25-agent-world-audit.md` | Agent World, security fixes, contact form, sitemaps |

---

## Priority Right Now

1. **Fiscal sponsor** — apply to Fractured Atlas or Chicago Community Trust this week. Everything else is blocked without this.
2. **Vercel env vars** — psychic-bassoon contact form broken in production until SUPABASE + SMTP vars are set.
3. **Supabase RLS** — 15 tables unprotected. Write policies before enabling.

---

## How to Use This Vault

- **Start a session:** Read `CLAUDE.md` + check `operations/master-tracker.md`
- **Before any task:** Revenue-check it. Use `/btw` if scope is fuzzy.
- **After a build:** Log the session in `sessions/YYYY-MM-DD-title.md`
- **After a mistake:** Append to `MEMORY.md` — lessons section
- **New grant found:** Add to `operations/grant-research-log.md`
- **New agent:** Create `agents/name.agent.md` following existing pattern
- **New repeatable workflow:** Create `skills/name.SKILL.md`
