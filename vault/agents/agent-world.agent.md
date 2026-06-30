# agent-world.agent.md — Agent World Gamified Dashboard
> Sims-style visual dashboard for all Plug AI agents.
> Source: studious-umbrella/agent-world/CLAUDE.md

---

## What This Is

A single-file React 18 app (CDN, no build step) that shows all active Plug AI agents as animated Sim characters in their own rooms. Click any agent to open their full profile with XP, level, achievements, streaks, and current task.

**Live URL:** https://agent-world-cam6stef.vercel.app  
**Repo:** morrisstephon51/studious-umbrella → `agent-world/`  
**Stack:** Single `index.html`, React 18 via CDN, all CSS inline, no dependencies, no paid services

---

## Active Agents in World

| Agent | Entity | Role | Status |
|---|---|---|---|
| AXIS | Plug AI | Executive Assistant + Ops Lead | working |
| CONTENT | Plug AI | Content Pipeline Agent | working |
| GRANT | Plug AI | Grant Research Agent | idle |
| CAREER | Personal | Job Opportunity Scanner | idle |
| ENROLLMENT | BigHeart | Enrollment Funnel Agent | working |
| VIDEO | Plug AI | AI Video Reel Generator | thinking |
| ARCHITECT | Plug AI | Psychic Octo Engine | idle |
| COMMUNITY | Plug AI | Community Intake Router | working |

---

## Agent Registry Fields

Each agent in the `AGENTS` array must have:

| Field | Description |
|---|---|
| `id` | Unique identifier |
| `name` | Display name |
| `role` | Agent function |
| `emoji` | Avatar character |
| `color` / `accent` / `text` | Color scheme |
| `repo` / `repoUrl` | GitHub repo |
| `entity` | `Plug AI`, `BigHeart`, or `Personal` |
| `status` | `working`, `thinking`, `idle`, `sleeping`, `blocked`, `done` |
| `xp` / `level` | Gamification stats |
| `done` | Tasks completed count |
| `streak` | Day streak count |
| `achievements` | Array of unlocked achievements |
| `task` | Current task shown in thought bubble |
| `skills` | Array of skill tags |

---

## XP System

- Each level requires 400 XP
- Progress bar: `(xp - (level-1)*400) / 400 * 100`
- Titles: Apprentice (1–2) → Agent (3–4) → Senior (5–6) → Principal (7–8) → Director (9+)

---

## Updating Agent Status

1. Edit the agent's `status` and `task` fields directly in `AGENTS` array inside `index.html`
2. Commit and push to `studious-umbrella` main → auto-redeploys on Vercel

Future: connect to a Supabase table, poll every 30s for live updates.

---

## Visual Design Reference

- Isometric grid floor animation
- Animated emoji avatars (walk / think / sleep CSS animations)
- Thought bubbles with circular tail (classic Sims style)
- Green plumbob diamond above selected agent
- Status dots with glow
- Dark cyberpunk color palette (`#0a0a0f` bg, `#1a1a2e` surfaces)
- XP leaderboard in sliding detail panel

---

*Source: studious-umbrella/agent-world/CLAUDE.md | Deploy: Vercel cam6stef team*
