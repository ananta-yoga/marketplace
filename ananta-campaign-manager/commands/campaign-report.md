---
description: Generate weekly or final campaign performance report
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion, TodoWrite
argument-hint: [campaign-slug] [weekly|final]
---

Generate a detailed performance report for a campaign using the kpi-analytics skill.

## Workflow

1. **Parse Arguments** — Determine:
   - Campaign slug from $1 (or ask)
   - Report type from $2: "weekly" or "final" (or determine automatically based on campaign status)

2. **Load Campaign Data** — Read:
   - `data/campaigns/{campaign-slug}.json` for config
   - `data/campaigns/{campaign-slug}-kpis.json` for historical KPI data (if exists)
   - Previous reports for trend comparison

3. **Pull Fresh Metrics** — From Meta Marketing API:
   - Campaign-level insights (spend, reach, impressions)
   - Ad set-level performance (by audience segment)
   - Ad-level performance (by creative asset)
   - Breakdown by day, platform, placement

4. **Generate Report** — Using the appropriate template from kpi-analytics skill:

   **Weekly Report:**
   - Executive summary (3 sentences)
   - Key metrics table (this week vs last week vs target)
   - Budget tracker (spend pace)
   - Channel performance breakdown
   - Top performing content
   - Insights and recommendations
   - Next week plan

   **Final Report:**
   - Campaign objective vs results
   - Full performance analysis by channel, audience, creative
   - ROI/ROAS analysis
   - Market penetration calculation
   - Audience insights
   - Creative insights
   - Detailed recommendations for future campaigns

5. **Save Report** — Write as Markdown to:
   - `data/campaigns/{campaign-slug}-report-week{N}.md` (weekly)
   - `data/campaigns/{campaign-slug}-report-final.md` (final)

6. **Update KPI History** — Append current metrics to the KPI tracking JSON.

7. **Google Sheets** — If the user wants, also:
   - Create or update a Google Sheet with the data
   - Format with conditional coloring for targets

8. **Deliver** — Present the report summary in chat and provide link to the full report file.

For weekly reports, also compare with the previous week and highlight significant changes (>10% swing in any KPI).
