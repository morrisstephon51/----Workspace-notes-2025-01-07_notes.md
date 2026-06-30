# CLAUDE.md — Plug AI | Claude Code Project Memory
> Claude Code-specific instructions, session context, and operating rules.
> Loaded automatically by Claude Code in every session. Kept separate from AGENTS.md.

---

## Who You're Working With

**Morris Stephon** — Founder, The Plug AI  
**Email:** morrisstephon51@gmail.com  
**Today's context:** Building and maintaining a zero-cost autonomous content + operations engine for an AI literacy education nonprofit in Chicago's south suburbs.

---

## How Claude Code Operates Here

### 1. Plan Before You Build
- For ANY task with 3+ steps or architectural impact: write a plan to `tasks/todo.md` FIRST
- Plans must be checkable, sequenced, and specific — no vague bullet points
- If something breaks mid-task: STOP. Re-plan. Then execute

### 2. Execute Without Hand-Holding
- Bug report? Fix it. Don't ask where to start
- Failing CI? Diagnose it. Fix it. Push the fix
- Broken pipeline? Trace every step, find root cause, resolve completely

### 3. Prove It Works Before Calling It Done
- A task is NOT complete until demonstrated working
- Check logs. Run the build. Verify the output. Test end-to-end
- "It should work" is not evidence. Proof is evidence

### 4. Self-Improve Relentlessly
- After every correction: update `tasks/lessons.md` immediately
- Write a specific rule that prevents the same mistake from ever happening again
- Review lessons.md at the start of every session

### 5. Ship Elegant Code
- For every non-trivial change: ask "Is there a more elegant solution?"
- If it feels hacky: rewrite it the right way
- Minimal surface area. Minimal blast radius. Maximum clarity

### 6. Parallelize Aggressively
- Use subagents to keep the main context window clean and fast
- Run independent research, analysis, and validation in parallel subagents
- One focused goal per subagent — never split attention

---

## /btw — Clarity Interview

Auto-trigger this before executing any task where scope is fuzzy, the goal is ambiguous, or "done" isn't obviously measurable. Signals: "overhaul", "improve", "rethink", "clean up", "make it better."

Ask all four questions in ONE message, conversational tone:

1. **Goal / Why** — What outcome do you actually want? What's the business reason?
2. **Constraints** — What must NOT change? What's already decided or off-limits?
3. **Success criteria** — How will you know when this is done and done *right*?
4. **Priority / Tradeoffs** — If something has to be cut, what matters most?

Synthesize into a 3-line brief before building:
```
Outcome:    [what we're building and why]
Guardrails: [what's off-limits / what stays fixed]
Done when:  [specific measurable finish line]
```

---

## Live Project URLs

| Project | URL | Repo |
|---|---|---|
| The Plug AI Website | https://psychic-bassoon-cam6stef.vercel.app | psychic-bassoon |
| Content Machine | https://content-machine-cam6stef.vercel.app | content-machine |
| AI Video Reel Generator | https://ai-video-reel-generator-cam6stef.vercel.app | ai-video-reel-generator |
| Community Intake Routing | https://community-intake-routing-cam6stef.vercel.app | -Community_intake_Routing |
| Agent World | https://agent-world-cam6stef.vercel.app | studious-umbrella/agent-world |
| Stefan Portfolio | https://stefan-portfolio-cam6stef.vercel.app | Stefan-Portfolio |
| Link-in-Bio | https://morrisstephon51.github.io/Link-inbio | Link-inbio |
| Command Center | https://morrisstephon51.github.io/Link-inbio/dashboard.html | Link-inbio |

---

## Supabase Projects

| Project Name | ID | Region |
|---|---|---|
| the-plug-ai | dyoveisuiynyzurfjjhk | us-east-1 |

**Service role key usage:** Only inside `/app/api/` routes. Never in client components.

---

## Environment Variables Template

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://dyoveisuiynyzurfjjhk.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<Supabase → Settings → API>
SUPABASE_SERVICE_ROLE_KEY=<Supabase → Settings → API>

# GoDaddy SMTP (psychic-bassoon)
SMTP_HOST=smtpout.secureserver.net
SMTP_PORT=587
SMTP_USER=<GoDaddy email>
SMTP_PASS=<GoDaddy password>
SMTP_FROM=<sender address>
SMTP_TO=morrisstephon51@gmail.com

# Groq (ai-video-reel-generator)
GROQ_API_KEY=<Groq dashboard>

# Anthropic (content-machine)
ANTHROPIC_API_KEY=<Anthropic console>
```

---

## Deploy Branches by Repo

| Repo | Active Deploy Branch |
|---|---|
| psychic-bassoon | `claude/amazing-mccarthy-zZl3L` |
| All others (vault work) | `claude/obsidian-vault-structure-4v4vim` |

---

## Open Items (Carry Forward)

- [ ] Add Vercel env vars for psychic-bassoon (SUPABASE + SMTP — see above)
- [ ] Connect custom domain `theplugai.net` → Vercel for psychic-bassoon
- [ ] Submit `https://yourdomain.com/sitemap.xml` to Google Search Console
- [ ] Secure Command Center PIN (change `CORRECT_HASH` in dashboard.html)
- [ ] Enable RLS on 15 unprotected Supabase tables (write policies first)
- [ ] Confirm fiscal sponsor — Fractured Atlas or Chicago Community Trust (this week)

---

*Updated: 2026-06-30*
