---
description: List all campaigns and their current status
allowed-tools: Read, Bash
---

List all marketing campaigns with their current status.

## Workflow

1. **Scan Campaign Files** — Read all JSON files in `data/campaigns/` that match the campaign schema.

2. **Display Summary Table** — Show:

| Campaign | Type | Status | Budget | Spent | Start | End | Key Metric |
|----------|------|--------|--------|-------|-------|-----|-----------|
| {title} | {type} | {status} | ${total} | ${spent} | {date} | {date} | {primary_kpi} |

3. **Group by Status** — Organize into:
   - Active campaigns (with days remaining)
   - Planned campaigns (upcoming)
   - Completed campaigns (with final ROAS/results)
   - Paused campaigns

4. **Quick Stats** — Show totals:
   - Total active campaigns
   - Total budget allocated
   - Total budget spent this month
   - Best performing campaign

5. **Suggest Actions** — Based on what's shown:
   - If no active campaigns: "Run `/campaign-new` to start a new campaign"
   - If campaigns need reports: "Run `/campaign-report {slug}` for detailed analysis"
   - If campaigns are ending soon: flag them for final reports
