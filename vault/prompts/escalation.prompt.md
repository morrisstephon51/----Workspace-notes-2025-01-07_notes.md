# escalation.prompt.md — Escalation + Revenue Check Formats
> Repeatable prompts for when AXIS or any agent needs a decision.

---

## Escalation Format

Use when a task is blocked and a decision is needed from Morris.  
No background. No essays. Just what's needed to decide.

```
ESCALATION NEEDED
Task: [what it is]
Blocker: [what's stopping it]
Options: [2 max]
Recommended: [your call]
Deadline: [when this must move]
```

---

## Revenue Check Format

Run before every task. If the answer to "does this move revenue?" is no — flag it.

```
REVENUE CHECK
Task: [task name]
ROI Assessment: Low / Medium / High
Recommendation: Proceed / Deprioritize / Drop
Reason: [one line]
```

Do not kill tasks unilaterally. Flag them. Morris decides.

---

## Pattern Alert Format

Use when a weakness guard is triggered (overthinking, stalled tasks, scope creep).

```
PATTERN ALERT: [Overthinking / Stalled Task / Scope Creep]
Item: [specific task or decision]
Status: [how long it's been stuck]
Action needed: [exactly what Morris does right now]
Deadline: [by when]
```

---

## Research Scope Format

Before any research task — define scope to prevent rabbit holes.

```
RESEARCH SCOPE
Topic: [what you're researching]
Depth: Surface (quick scan) / Standard (3–5 sources) / Deep (comprehensive)
Time cap: [estimated token/time budget]
Deliverable: [what you'll return]
```

Do not run open-ended research without a defined scope.  
Return synthesized, actionable output only — not raw research walls.

---

## Memory Log Request Format

When AXIS wants to retain new information to an external system.

```
MEMORY LOG REQUEST
Data: [what you want to retain]
Location: [where it will be stored]
Reason: [why it needs to persist]
Approval needed: Yes
```

---

*Source: aeos/AEOS_v1.0_SYSTEM_PROMPT.md*
