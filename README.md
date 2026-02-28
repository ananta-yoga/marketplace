# Ananta Yoga — Claude Code Plugin Marketplace

Plugin marketplace for **Ananta Yoga & Meditation** — manage your website, marketing campaigns, and content through natural language commands in Claude Code.

## Installation

Add this marketplace in Claude Code:

```
/install-plugin ananta-yoga/marketplace
```

Then install the plugins you need from the marketplace.

## Available Plugins

### ananta-cms

AI-powered content management system for the Ananta Yoga & Meditation website.

**11 slash commands:**

| Command | Description |
|---------|-------------|
| `/deploy` | Create a PR from dev → main for production |
| `/approve` | Merge the latest deploy PR to go live |
| `/edit-calendar` | Update the weekly class schedule |
| `/edit-studio` | Edit "The Studio" home section |
| `/edit-offerings` | Edit yoga/meditation/sound offerings |
| `/edit-space` | Manage the studio photo carousel |
| `/edit-testimonials` | Add or edit community testimonials |
| `/edit-footer` | Update footer info and social links |
| `/create-event` | Create events (Sound Bath, Workshop, Ceremony, Talk) |
| `/create-retreat` | Create retreat detail pages |
| `/create-blog` | Write blog posts in Ananta voice |

**2 skills:** web-management, web-content

---

### ananta-campaign-manager

End-to-end marketing campaign manager — plan campaigns, create Canva assets, publish to Meta (Facebook/Instagram/WhatsApp), track KPIs, and generate reports.

**6 slash commands:**

| Command | Description |
|---------|-------------|
| `/campaign-new [title]` | Start a new campaign with guided setup wizard |
| `/campaign-list` | View all campaigns and their status |
| `/campaign-assets [slug]` | Create and manage Canva visuals for a campaign |
| `/campaign-publish [slug]` | Publish campaign to Meta platforms |
| `/campaign-status [slug]` | Check current KPIs and performance |
| `/campaign-report [slug]` | Generate weekly or final performance report |

**4 skills:** campaign-strategy, creative-director, meta-ads-manager, kpi-analytics

**3 agents:** creative-producer, campaign-analyst, meta-publisher

## Requirements

- **ananta-cms**: Access to [ananta-yoga/ananta-web](https://github.com/ananta-yoga/ananta-web), Node.js
- **ananta-campaign-manager**: Meta Business API credentials, Canva MCP connector

## Live Site

https://ananta-yoga.github.io/ananta-web/
