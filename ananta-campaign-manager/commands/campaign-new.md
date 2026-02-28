---
description: Start a new marketing campaign with guided setup
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion, TodoWrite
argument-hint: [campaign-title]
---

Start a new marketing campaign using the campaign-strategy skill.

## Setup Workflow

1. **Collect Campaign Brief** — Ask the user for:
   - Campaign title (use $ARGUMENTS if provided, otherwise ask)
   - Campaign type (show the 14 types from campaign-strategy with descriptions)
   - Target audience description
   - Brand voice / messaging tone
   - Primary goal
   - Budget (total and daily)
   - Duration / schedule
   - Channels (Facebook, Instagram, WhatsApp, or all)
   - Key message or theme
   - Any seed images to upload

2. **Validate & Recommend** — Based on the goal:
   - Recommend the best campaign type if not specified
   - Suggest a multi-campaign sequence if appropriate
   - Propose KPIs and success targets
   - Estimate realistic results based on budget

3. **Create Campaign File** — Generate a JSON config file at:
   `data/campaigns/{campaign-slug}.json`
   following the schema defined in the campaign-strategy skill.

4. **Generate Task Schedule** — Create a dated task list with:
   - Asset creation deadlines
   - Review checkpoints
   - Publishing dates
   - KPI check dates
   - Report generation date

5. **Create TodoList** — Set up tracking todos for all campaign tasks.

6. **Next Steps** — Tell the user:
   - Run `/campaign-assets` to start creating visuals
   - Run `/campaign-publish` when assets are ready
   - Run `/campaign-status` to check progress anytime

Save all campaign data to the workspace folder under `data/campaigns/`.
