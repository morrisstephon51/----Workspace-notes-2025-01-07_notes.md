# job-scan.SKILL.md — Job Opportunity Scanner
> Repeatable ability: daily job scan, score, and cover letter generation.
> Invoke with: /scan

---

## What This Skill Does

1. Searches ZipRecruiter + Indeed for jobs matching config keywords
2. Scores each result on 4 dimensions (title, keywords, location, salary)
3. Selects top 3 matches above the alert threshold
4. Writes a tailored cover letter for each match
5. Saves results to `jobs/scan-YYYY-MM-DD.md`

---

## How to Run

```
/scan
```

Results are saved to `jobs/scan-YYYY-MM-DD.md` in the `job_opportunity_scanner` repo.

---

## Configuration

Edit `config.py` in `job_opportunity_scanner/`:

| Field | Default | Description |
|---|---|---|
| `SALARY_FLOOR` | 55000 | Minimum acceptable salary (USD/year) |
| `SEARCH_KEYWORDS` | EdTech, AI, Healthcare IT, IT Support | Keywords to search |
| `LOCATIONS` | Chicago IL, Remote | Target cities |
| `ALERT_SCORE_THRESHOLD` | 8 | Score that triggers HIGH FIT alert |
| `AGENCY_BLOCKLIST` | ["Robert Half", ...] | Staffing agencies to exclude |
| `BACKGROUND` | Morris Stephon bio | Bio injected into cover letter prompts |

---

## Scoring Logic

From `scorer.py`:

| Dimension | Weight |
|---|---|
| Title match | 40% |
| Keyword match | 30% |
| Location | 20% |
| Salary | 10% |

---

## Constraints

- Jobs posted within last 7 days only
- No staffing agency postings
- Cover letters are tailored per job — no generic templates
- Does NOT auto-apply — Morris clicks Apply

---

## Tools Used

- ZipRecruiter MCP — job search
- Indeed MCP — job search
- Claude Code — scoring + cover letter generation

---

## Output Format

Each scan file contains:
- Sources, tracks, salary floor header
- Top 3 matches with fit scores (e.g., 10/10, 8/10)
- Per match: title, company, location, salary, source, apply link, why it fits
- Tailored cover letter for each match

---

## Scan History

| Date | Top Match | Score |
|---|---|---|
| 2026-06-05 | Curriculum Developer, Greenwood Project | 10/10 |

---

*Repo: job_opportunity_scanner | Skill invoked with /scan*
