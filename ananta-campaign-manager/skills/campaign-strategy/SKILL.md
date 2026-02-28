---
name: campaign-strategy
description: >
  This skill should be used when the user asks to "plan a campaign", "start a new campaign",
  "what type of campaign should I run", "campaign strategy", "marketing funnel",
  "audience targeting", "campaign playbook", or needs help choosing between campaign types
  like seed, intrigue, lead generation, sales, recapture, or retention campaigns.
  Also trigger when the user mentions "campaña", "estrategia", "tipo de campaña",
  "público objetivo", or "funnel de ventas".
version: 0.1.0
---

# Campaign Strategy Engine

Plan, structure, and execute marketing campaigns for yoga and wellness studios. This skill contains the complete campaign playbook with 14 campaign types, audience frameworks, and funnel stages.

## Campaign Lifecycle

Every campaign follows this lifecycle:

1. **Strategy** → Define type, audience, goal, budget, timeline
2. **Creative** → Design assets in Canva (use creative-director skill)
3. **Setup** → Configure Meta ads, audiences, tracking pixels
4. **Launch** → Publish across channels (Facebook, Instagram, WhatsApp)
5. **Monitor** → Track KPIs weekly (use kpi-analytics skill)
6. **Optimize** → Adjust based on performance data
7. **Report** → Generate final report with learnings

## Campaign Types

See `references/campaign-types.md` for the complete playbook with 14 campaign types, each containing objectives, KPIs, duration, budget ranges, content pillars, and funnel position.

Quick reference of available types:

| # | Type | Goal | Funnel Stage | Typical Duration |
|---|------|------|-------------|-----------------|
| 1 | Seed | Build awareness | Top | 2-4 weeks |
| 2 | Intrigue | Create curiosity | Top | 1-2 weeks |
| 3 | Lead Generation | Capture contacts | Middle | 2-4 weeks |
| 4 | Launch | New offering debut | Middle | 1-2 weeks |
| 5 | Sales/Conversion | Drive purchases | Bottom | 1-3 weeks |
| 6 | Recapture | Win back inactive | Bottom | 2-3 weeks |
| 7 | Retention/Loyalty | Keep students engaged | Post-sale | Ongoing |
| 8 | Referral | Word-of-mouth growth | Post-sale | Ongoing |
| 9 | Seasonal | Holiday/trend-based | Full funnel | 2-4 weeks |
| 10 | Community Building | Deepen engagement | Middle | Ongoing |
| 11 | Testimonial/Social Proof | Build trust | Middle | 2-3 weeks |
| 12 | Educational/Value | Establish authority | Top | Ongoing |
| 13 | Event Promotion | Fill specific events | Full funnel | 2-4 weeks |
| 14 | Partnership | Cross-promote | Top-Middle | 2-4 weeks |

## Campaign Data Structure

When creating a new campaign, collect and store this data in `data/campaigns/{campaign-slug}.json`:

```json
{
  "id": "camp-2026-02-seed-01",
  "title": "Campaign Title",
  "type": "seed",
  "status": "planning|active|paused|completed",
  "audience": {
    "description": "Free-text audience description",
    "demographics": { "age_range": "25-45", "gender": "all", "location": "local" },
    "interests": ["yoga", "meditation", "wellness"],
    "custom_audiences": [],
    "lookalike_sources": []
  },
  "brand_voice": "Description of tone and messaging approach",
  "goal": "Primary campaign objective",
  "kpis": {
    "primary": { "metric": "new_leads", "target": 100 },
    "secondary": [{ "metric": "reach", "target": 5000 }]
  },
  "budget": { "total": 500, "currency": "USD", "daily": 25 },
  "schedule": {
    "start_date": "2026-03-01",
    "end_date": "2026-03-28",
    "phases": []
  },
  "channels": ["facebook", "instagram", "whatsapp"],
  "assets": [],
  "meta_campaign_id": null,
  "created_at": "2026-02-28T00:00:00Z",
  "updated_at": "2026-02-28T00:00:00Z"
}
```

## Campaign Planning Workflow

When the user wants to start a new campaign:

1. Ask for the campaign brief (title, audience, goal, message)
2. Recommend the best campaign type based on the goal
3. Suggest a multi-phase approach if appropriate (e.g., Seed → Intrigue → Launch → Sales)
4. Define KPIs and success criteria
5. Create the campaign data file
6. Generate a task schedule with dates
7. Hand off to creative-director skill for asset creation

## Audience Framework

See `references/audience-framework.md` for detailed targeting strategies.

Core audience segments for yoga/wellness:

- **Curious Beginners** — Never tried yoga, interested in wellness
- **Lapsed Practitioners** — Used to practice, fell off
- **Active Seekers** — Currently looking for a studio
- **Loyal Students** — Current regular attendees
- **Workshop Enthusiasts** — Love special events and immersions
- **Digital Nomads** — Prefer online or hybrid options

## Multi-Campaign Sequences

Complex launches often chain multiple campaign types:

**New Workshop Launch Sequence:**
1. Educational Campaign (4 weeks) → build authority
2. Seed Campaign (2 weeks) → plant awareness
3. Intrigue Campaign (1 week) → create curiosity
4. Launch Campaign (1 week) → announce with early-bird
5. Sales Campaign (2 weeks) → drive conversions
6. Recapture Campaign (1 week) → catch stragglers

## File Storage

All campaign files are stored under the workspace folder:

```
data/
├── campaigns/
│   ├── {campaign-slug}.json     # Campaign config
│   ├── {campaign-slug}-kpis.json # KPI tracking data
│   └── {campaign-slug}-report.md # Final report
├── assets/
│   └── {campaign-slug}/         # Creative assets
└── templates/
    └── campaign-brief.md        # Blank brief template
```
