# Ananta Yoga — Claude Code Plugin Marketplace

Plugin marketplace for **Ananta Yoga & Meditation** — manage your website, content, and deployments through natural language commands in Claude Code.

## Installation

Add this marketplace in Claude Code:

```
/install-plugin ananta-yoga/marketplace
```

Then install the **ananta-cms** plugin from the marketplace.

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

**2 skills:**

- **web-management** — Deployment workflow and site section editing
- **web-content** — Event, retreat, and blog post creation with brand voice

## Requirements

- Access to the [ananta-yoga/ananta-web](https://github.com/ananta-yoga/ananta-web) repository
- Node.js (for build verification)

## Live Site

https://ananta-yoga.github.io/ananta-web/
