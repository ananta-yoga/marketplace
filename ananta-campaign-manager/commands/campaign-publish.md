---
description: Publish campaign to Meta (Facebook, Instagram, WhatsApp)
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion, TodoWrite
argument-hint: [campaign-slug]
---

Publish a campaign to Meta platforms using the meta-ads-manager skill.

## Pre-flight Checks

1. **Load Campaign** — Read `data/campaigns/{campaign-slug}.json`
2. **Verify Assets** — Confirm all required assets are created and exported
3. **Verify Meta Access** — Check that META_ACCESS_TOKEN and META_AD_ACCOUNT_ID are configured
4. **Verify Budget** — Confirm budget and schedule with user

## Publishing Workflow

1. **Upload Creatives** — Upload exported images to Meta Ad Account

2. **Create Campaign** — Using Meta Marketing API:
   - Set the campaign objective based on campaign type mapping in meta-ads-manager skill
   - Set campaign budget (daily or lifetime)
   - Set campaign name matching the campaign title

3. **Create Ad Sets** — For each audience segment:
   - Configure targeting (interests, demographics, location)
   - Set placements (automatic or specific: Feed, Stories, Reels)
   - Set schedule (start and end dates)
   - Set bid strategy (lowest cost recommended for most)

4. **Create Ads** — For each creative asset:
   - Combine image + primary text + headline + CTA
   - Set the destination URL or WhatsApp number
   - Preview the ad and show to user for approval

5. **Configure Tracking** — Set up:
   - Meta Pixel events (if not already configured)
   - UTM parameters for links
   - Conversion tracking

6. **Submit for Review** — After user confirms:
   - Submit ads to Meta review (typically 24h approval)
   - Update campaign status to "active" in the JSON file
   - Store Meta campaign ID and ad set IDs in campaign config

7. **Schedule Monitoring** — Remind the user to:
   - Check ad approval status in 24 hours
   - Run `/campaign-status` after 48 hours for initial data
   - Set up weekly `/campaign-report` schedule

IMPORTANT: Always confirm with the user before submitting ads. Show a clear summary of what will be published, the budget that will be spent, and the schedule.
