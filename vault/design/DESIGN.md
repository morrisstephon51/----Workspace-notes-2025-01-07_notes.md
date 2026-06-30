# DESIGN.md — Plug AI Design System
> Design rules for all UI work across The Plug AI properties.
> For consistent colors, spacing, typography, and component patterns.

---

## Brand Tokens (Source of Truth)

All values live in `lib/brand.ts` in the psychic-bassoon repo.  
**Never hardcode hex values — always import from `lib/brand.ts`.**

### Color Palette

| Token | Hex | Use |
|---|---|---|
| Primary text | `#1A0533` | Headings, body text |
| Secondary text | `#6B5A8E` | Subheadings, captions, labels |
| Primary purple | `#7C3AED` | CTAs, active states, highlights |
| Primary green | `#22C55E` | Success states, badges, accents |
| Card border | `#EDE9FE` | Card outlines, dividers |
| Background | White / `#F9F7FF` light wash | Page backgrounds |

### Typography

| Token | Value | Use |
|---|---|---|
| Heading font | Space Grotesk | All headings (H1–H4) |
| Body font | Inter | Body text, UI labels |

### Dark Cyberpunk Palette (Agent World)

Used in `studious-umbrella/agent-world/index.html` only.

| Token | Value | Use |
|---|---|---|
| Background | `#0a0a0f` | Page background |
| Surface | `#1a1a2e` | Cards, panels |
| Purple accent | `#7c3aed` | Active agents, XP bars |
| Green status | `#22c55e` | Working status, health |
| Amber alert | `#f59e0b` | Thinking status, warnings |

---

## Platform Video Specs

Reference for all content generation tools (AI Video Reel Generator, Content Machine):

| Platform | Ratio | Max Duration | LUFS |
|---|---|---|---|
| TikTok | 9:16 | 600s | -14 |
| Instagram Reels | 9:16 | 90s | -14 |
| YouTube Shorts | 9:16 | 60s | -14 |
| Twitter/X | 16:9 | 140s | -14 |
| LinkedIn | 1:1 | 600s | -14 |
| Facebook | 9:16 | 240s | -14 |

---

## UX Rules (All Properties)

| Rule | Value |
|---|---|
| CTA position (video) | Must appear before 60% of video duration |
| Min scene duration | 1.5 seconds |
| Max scene duration | 5 seconds |
| Caption sync | Simultaneous with spoken word |
| WCAG contrast minimum | 4.5:1 on all text overlays |
| Mobile font size minimum | 24pt equivalent for any on-screen text |
| Composition | Rule of thirds on hero frame |

---

## Component Conventions

- Cards: `rounded-xl` border, `EDE9FE` border color, white background
- Buttons (primary): `bg-[#7C3AED]` text white, `hover:bg-[#6d28d9]`
- Buttons (secondary): `border border-[#7C3AED] text-[#7C3AED]`, transparent bg
- Input borders: default gray, focus ring `ring-[#7C3AED]`
- Status badges: green = success, amber = in progress, red = error
- Gradients: `from-[#7C3AED] to-[#5b21b6]` for hero sections only

---

## Content Machine — Design System Reference (Supabase)

Stored in the `design_system` table, updated by the Design Quality Agent:

```json
{
  "colors": { "primary": "#7C3AED", "secondary": "#6B5A8E", "accent": "#22C55E" },
  "typography": { "headline_size": "32px", "body_size": "16px", "font_family": "Space Grotesk / Inter" },
  "contrast_minimum": 4.5,
  "ux_rules": {
    "cta_position": "before_60_percent",
    "min_scene_duration_sec": 1.5,
    "max_scene_duration_sec": 5,
    "caption_sync": "simultaneous"
  }
}
```

---

## Multi-Agent Review Council — Design Scoring

The **Design Quality Agent** scores content against these rules:

- WCAG contrast ratio on all text overlays (minimum 4.5:1)
- Font size readable at mobile screen size (≥24pt equivalent)
- Visual hierarchy: most important element is most prominent
- Color palette matches brand system
- No visual clutter; rule of thirds composition on hero frame

Score threshold: content must score ≥80 composite to auto-approve.

---

*Updated: 2026-06-30 | Pull brand.ts for latest token values*
