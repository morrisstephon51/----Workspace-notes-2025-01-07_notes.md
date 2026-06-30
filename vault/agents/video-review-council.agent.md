# video-review-council.agent.md — Multi-Agent Review Council
> 6 specialist agents that review every piece of AI-generated content before publish.
> Source: ai-video-reel-generator/tasks/todo.md

---

## Council Overview

Every video draft passes through all 6 agents in parallel. The Master Review Agent aggregates scores and decides: approve / revise / regenerate.

No human gatekeeper required — the council replaces creative director, UX lead, brand manager, and content strategist simultaneously.

---

## Decision Logic

```
composite_score = weighted avg of all agent scores

  Viral Weight:    30%
  Design Weight:   20%
  Brand Weight:    20%
  UX Weight:       15%
  Strategy Weight: 15%

≥ 80   → AUTO-APPROVE → publish queue
60–79  → AUTO-REVISE → agent notes injected back into generation pipeline (max 2 rounds)
< 60   → REGENERATE → enhanced prompt rewritten with critique baked in
```

---

## Agent 1 — Viral Potential Agent

**Weight:** 30%  
**Scores:** /100

Criteria:
- **Hook:** Does the first line create an immediate curiosity gap?
- **First 3 seconds:** Would a scroller stop thumbing?
- **Emotional trigger:** Fear of missing out, surprise, aspiration, or relatability?
- **Trend alignment:** Is this topic surging right now?
- **Pattern match:** Does it mirror the structure of currently-viral content in the niche?

---

## Agent 2 — Design Quality Agent

**Weight:** 20%  
**Scores:** /100  
**References:** Live design system in Supabase `design_system` table

Criteria:
- WCAG contrast ratio on all text overlays (minimum 4.5:1)
- Font size readable at mobile screen size (≥24pt equivalent)
- Visual hierarchy: most important element is most prominent
- Color palette matches brand system
- No visual clutter; rule of thirds composition on hero frame

---

## Agent 3 — Brand Voice Agent

**Weight:** 20%  
**Scores:** /100  
**References:** `style_profiles` table in Supabase

Criteria:
- Tone score: does this match the brand's documented tone (bold/casual/expert)?
- Hook pattern: does the opening use one of the brand's proven hook formats?
- Vocabulary: any language that conflicts with brand positioning?
- CTA: is there one, and does it match the funnel stage (awareness/conversion)?

---

## Agent 4 — UX/UI Agent

**Weight:** 15%  
**Scores:** /100

Criteria:
- Is the CTA visible within the first 60% of the video?
- Do captions appear before or simultaneous with the spoken word?
- Are scene cuts faster than 5 seconds (short-form UX expectation)?
- Is the thumbnail frame compelling as a static image?
- Does the pacing match the platform (TikTok faster, LinkedIn slower)?

---

## Agent 5 — Content Strategy Agent

**Weight:** 15%  
**Scores:** /100  
**References:** `post_analytics` history in Supabase

Criteria:
- Hashtag mix: 3 niche-specific + 2 trending + 1 brand?
- Platform-specific caption format applied?
- Does this piece serve a clear funnel stage (top/mid/bottom)?
- Posting cadence: is this topic too similar to the last 3 posts?
- Growth angle: does this have a reason for shares/saves beyond views?

---

## Agent 6 — Platform Compliance Agent

**Weight:** Pass / Fail (blocks approval if fail)  
**References:** Platform presets in Supabase `design_system.platform_presets`

Criteria:
- Video: correct aspect ratio per platform (9:16 / 1:1 / 16:9)
- Duration within platform limits (TikTok ≤10min, Shorts ≤60s, etc.)
- Audio: normalized to -14 LUFS (platform standard)
- No copyrighted audio detected (frequency fingerprint check)
- Caption character limits per platform respected

---

## Master Review Agent

Aggregates scores from all 6 agents, writes critique, makes the decision.  
On REVISE: injects agent notes back into the generation pipeline.  
On REGENERATE: rewrites the enhanced prompt with critique baked in, starts fresh.  
Max 2 revision rounds before escalating to REGENERATE.

---

## Fallback Chains (Self-Heal)

```
Images:  Pollinations.ai → HuggingFace SDXL → text-on-color card
Video:   CogVideoX → AnimateDiff → Ken Burns on images
Voice:   edge-tts → gTTS → silent + captions only
LLM:     Groq Llama 3.3 → Groq Llama 3.1 → Groq Mixtral
Post:    Retry ×3 with backoff → queue next window → log + alert
```

---

*Source: ai-video-reel-generator/tasks/todo.md*
