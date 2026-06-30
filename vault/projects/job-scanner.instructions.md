# job-scanner.instructions.md — Job Opportunity Scanner
> File-specific rules for morrisstephon51/job_opportunity_scanner.

---

## Overview

**Repo:** morrisstephon51/job_opportunity_scanner  
**Purpose:** Daily AI/EdTech/Healthcare IT job scanner. Surfaces top 3 matches with fit scores and tailored cover letters.  
**Status:** Repo exists. Audit needed to confirm what's built.

---

## How to Run

```
/scan
```

Output saved to `jobs/scan-YYYY-MM-DD.md`.

---

## Configuration (config.py)

| Field | Default |
|---|---|
| `SALARY_FLOOR` | 55000 |
| `SEARCH_KEYWORDS` | EdTech, AI, Healthcare IT, IT Support |
| `LOCATIONS` | Chicago IL, Remote |
| `ALERT_SCORE_THRESHOLD` | 8 |
| `AGENCY_BLOCKLIST` | staffing agency names |
| `BACKGROUND` | Morris Stephon bio for cover letters |

---

## Scoring (scorer.py)

| Dimension | Weight |
|---|---|
| Title match | 40% |
| Keyword match | 30% |
| Location | 20% |
| Salary | 10% |

---

## Constraints

- Jobs posted within last 7 days only
- No staffing agency postings (checked against `AGENCY_BLOCKLIST`)
- Cover letters tailored per job — no generic templates
- Does NOT auto-apply — Morris clicks Apply

---

## Tools Used

- ZipRecruiter MCP
- Indeed MCP
- Claude Code (scoring + cover letter generation)

---

## Scan History

| Date | Top Match | Company | Score |
|---|---|---|---|
| 2026-06-05 | Curriculum Developer and LMS Specialist | Greenwood Project | 10/10 |
| 2026-06-05 | Online Education Manager | RSNA | 8/10 |
| 2026-06-05 | Curriculum Content Developer | StrongMind | 8/10 |

---

## Priority

Track 2 (time-capped). Run weekly when Track 1 funding work is on track.

---

*Source: job_opportunity_scanner/CLAUDE.md | Updated: 2026-06-30*
