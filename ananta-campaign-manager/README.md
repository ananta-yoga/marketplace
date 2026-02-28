# Ananta Campaign Manager

End-to-end marketing campaign management plugin for Claude Code. Plan campaigns, create Canva assets, publish to Meta (Facebook/Instagram/WhatsApp), track KPIs, and generate performance reports.

Ships with Ananta Sound Experience defaults (yoga & wellness studio), fully customizable for any brand.

## What It Does

- **Plan campaigns** from 14 proven campaign types (seed, intrigue, lead gen, sales, recapture, and more)
- **Create visual assets** in Canva with AI-powered design generation
- **Publish ads** to Facebook, Instagram, and WhatsApp via Meta Marketing API
- **Track KPIs** with automated weekly and final reports
- **Analyze performance** with market penetration calculations and optimization recommendations

## Quick Start

1. Run `/campaign-new` to start your first campaign
2. Run `/campaign-assets` to create visuals in Canva
3. Run `/campaign-publish` to go live on Meta
4. Run `/campaign-report` for weekly performance updates

## Commands (6)

| Command | Description |
|---------|-------------|
| `/campaign-new [title]` | Start a new campaign with guided setup wizard |
| `/campaign-list` | View all campaigns and their status |
| `/campaign-assets [slug]` | Create and manage Canva visuals for a campaign |
| `/campaign-publish [slug]` | Publish campaign to Meta platforms |
| `/campaign-status [slug]` | Check current KPIs and performance |
| `/campaign-report [slug] [weekly\|final]` | Generate performance report |

## Skills (4)

| Skill | Purpose |
|-------|---------|
| `campaign-strategy` | Campaign planning, 14 campaign types, audience frameworks |
| `creative-director` | Canva asset creation workflows, brand guidelines |
| `meta-ads-manager` | Meta Marketing API, ad creation, audience targeting |
| `kpi-analytics` | KPI frameworks, weekly/final reporting, market penetration |

## Agents (3)

| Agent | Role |
|-------|------|
| `creative-producer` | Autonomously produces all Canva assets for a campaign |
| `campaign-analyst` | Analyzes performance data and generates detailed reports |
| `meta-publisher` | Handles Meta ad setup, audience config, and publishing |

## Setup

### Meta Business API

```bash
export META_APP_ID="your_app_id"
export META_APP_SECRET="your_app_secret"
export META_ACCESS_TOKEN="your_long_lived_token"
export META_AD_ACCOUNT_ID="act_your_account_id"
```

### Canva

Ensure the Canva MCP connector is active in your Claude session.
