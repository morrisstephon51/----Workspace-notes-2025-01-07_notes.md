# btw-clarity.SKILL.md — /btw Clarity Interview
> Repeatable ability: clarify scope before executing any fuzzy task.
> Auto-trigger on ambiguous requests. Invoke manually with /btw.

---

## When to Trigger

Auto-trigger BEFORE executing any task where:
- Scope is fuzzy
- The goal is ambiguous
- "Done" isn't obviously measurable
- The request contains any of: "overhaul", "improve", "rethink", "clean up", "make it better", "redesign", "fix everything"
- The task touches multiple systems

Skip for simple, obvious fixes — don't over-engineer small changes.

---

## The Interview (4 Questions, 1 Message)

Ask all four in one message, conversational tone:

> **1. Goal / Why** — What outcome do you actually want? What's the business reason this matters?
>
> **2. Constraints** — What must NOT change? What's already decided or off-limits?
>
> **3. Success criteria** — How will you know when this is done and done *right*?
>
> **4. Priority / Tradeoffs** — If something has to be cut, what matters most?

---

## After the Answers: 3-Line Brief

Synthesize the answers, then confirm before building:

```
Outcome:    [what we're building and why]
Guardrails: [what's off-limits / what stays fixed]
Done when:  [specific measurable finish line]
```

Do NOT start building until Morris confirms the brief.

---

## Example (Good)

**User says:** "Can you improve the contact page?"

**/btw triggers:**
> A few quick questions before I start:
>
> 1. **Goal** — What outcome are you after? More form submissions, better mobile experience, a visual redesign?
> 2. **Constraints** — What must stay the same? The fields? The Supabase integration? The overall layout?
> 3. **Success criteria** — How will you know when the contact page is improved correctly?
> 4. **Tradeoffs** — If we can only do one thing, what matters most — design, copy, or functionality?

**Morris answers:** "More conversions. Keep the existing fields. It looks cold on mobile. Mobile first."

**Brief confirmed:**
```
Outcome:    Improve mobile conversion rate on the contact page
Guardrails: Keep all 6 existing fields and the Supabase/email integration unchanged
Done when:  Form looks warm and trustworthy on iPhone SE; submit CTA is above the fold
```

**Now building begins.**

---

## Why This Exists

Without /btw, "improve the contact page" can mean:
- Add a field
- Remove a field
- Redesign the whole page
- Fix a CSS bug
- Rewrite the copy
- Add analytics

/btw prevents wasted build cycles by getting alignment before any code is written.

---

*Global skill — applies in all repos. Source: psychic-bassoon/CLAUDE.md + ai-video-reel-generator/CLAUDE.md*
