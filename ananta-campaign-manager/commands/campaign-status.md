---
description: Check campaign status and current KPIs
allowed-tools: Read, Write, Bash, AskUserQuestion
argument-hint: [campaign-slug]
---

Check the current status and performance of a campaign using the kpi-analytics skill.

## Workflow

1. **Load Campaign** — Read `data/campaigns/{campaign-slug}.json`
   If no argument provided, list all campaigns and their statuses.

2. **Check Campaign Phase** — Determine if campaign is:
   - **Planning** → Show task completion progress
   - **Active** → Pull live metrics from Meta
   - **Paused** → Show last known metrics + reason for pause
   - **Completed** → Show final results summary

3. **For Active Campaigns** — Pull current metrics:
   - Use Meta Marketing API to get campaign insights
   - Calculate all relevant KPIs based on campaign type
   - Compare against target KPIs from campaign config
   - Calculate budget pace (actual spend vs planned)

4. **Display Dashboard** — Show a formatted summary:
   ```
   Campaign: {title}
   Status: {status} | Day {current_day} of {total_days}
   Budget: ${spent} / ${total} ({percent}%)

   Key Metrics:
   {metrics_table_based_on_campaign_type}

   Performance vs Target:
   {comparison_with_color_indicators}
   ```

5. **Quick Insights** — Provide 2-3 actionable observations:
   - What's working well
   - What needs attention
   - Suggested optimizations

6. **For All Campaigns View** — If no specific campaign:
   Show a summary table of all campaigns with status, budget pace, and key metric.
