---
name: meta-ads-manager
description: >
  This skill should be used when the user asks to "create a Facebook ad",
  "publish to Instagram", "set up Meta campaign", "configure ad audiences",
  "launch ads", "manage Meta Business", "create WhatsApp campaign",
  "retargeting", "lookalike audience", "pixel events", "ROAS tracking",
  or needs to interact with the Meta Marketing API for campaign management.
  Also trigger on "publicar en Meta", "crear campaña de Facebook",
  "audiencia personalizada", "anuncios de Instagram", or "Click-to-WhatsApp".
version: 0.1.0
---

# Meta Ads Manager — Campaign Publishing & Management

Manage the full lifecycle of Meta advertising campaigns across Facebook, Instagram, and WhatsApp using the Meta Marketing API.

## MCP Integration

This plugin uses the `meta-ads-mcp` server for API access. Ensure the following environment variables are configured:

- `META_APP_ID` — Meta App ID
- `META_APP_SECRET` — Meta App Secret
- `META_ACCESS_TOKEN` — Long-lived access token
- `META_AD_ACCOUNT_ID` — Ad account ID (format: act_XXXXXXXXX)

## Campaign Structure in Meta

Meta campaigns follow a three-level hierarchy:

```
Campaign (objective & budget)
  └── Ad Set (audience, placement, schedule, bid)
       └── Ad (creative: image/video + copy + CTA)
```

## Campaign Objectives by Campaign Type

| Campaign Type | Meta Objective | Optimization |
|--------------|---------------|-------------|
| Seed | AWARENESS / REACH | Impressions |
| Intrigue | ENGAGEMENT | ThruPlay / Post Engagement |
| Lead Generation | LEAD_GENERATION | Leads |
| Launch | TRAFFIC | Link Clicks |
| Sales/Conversion | CONVERSIONS | Purchase / AddToCart |
| Recapture | CONVERSIONS | Custom Events |
| Retention | ENGAGEMENT | Post Engagement |
| Referral | MESSAGES | Conversations |
| Event Promotion | EVENT_RESPONSES | Event Responses |

## Audience Configuration

### Custom Audiences
- **Website Visitors** — People who visited specific pages (requires Pixel)
- **Customer List** — Upload email/phone list from Mailchimp
- **Engagement** — People who interacted with posts/page
- **Video Viewers** — People who watched videos (25%, 50%, 75%, 95%)

### Lookalike Audiences
Create from best-performing custom audiences. Recommended sizes:
- 1% — Most similar (highest quality, smallest reach)
- 1-3% — Balanced (recommended starting point)
- 3-5% — Broader reach (for awareness campaigns)

### Interest-Based Targeting (for Yoga/Wellness)
Core interests: Yoga, Meditation, Mindfulness, Wellness, Sound healing, Chakras, Spiritual growth, Holistic health, Self-care, Mental health awareness

Behavioral: Health & fitness enthusiasts, Organic food buyers, Spa & wellness visitors, Recent movers (new to area)

## Ad Creative Best Practices

**Image Ads:**
- Maximum 20% text on image (Meta penalizes text-heavy images)
- Use high-quality lifestyle photography
- Show real people, not stock photos when possible
- Include brand colors subtly

**Copy Structure:**
- Hook (first line): Question or bold statement
- Body: Value proposition + social proof
- CTA: Clear call-to-action with urgency

**WhatsApp Click-to-Message Ads:**
- Objective: MESSAGES
- Destination: WhatsApp Business number
- Welcome message: Auto-greeting configured in WhatsApp Business
- Best for: Direct inquiries, bookings, personal follow-up

## Publishing Workflow

1. **Verify Assets** — Ensure all Canva exports are ready (PNG/JPG)
2. **Upload Creatives** — Upload images to Meta Ad Account
3. **Create Campaign** — Set objective and budget
4. **Create Ad Set** — Configure audience, placements, schedule
5. **Create Ad** — Combine creative + copy + CTA
6. **Review** — Check ad preview, confirm with user
7. **Submit** — Publish (ads go to Meta review, typically 24h)

## Budget Recommendations

| Campaign Type | Daily Budget (USD) | Duration | Total |
|--------------|-------------------|----------|-------|
| Seed | $5-15 | 14-28 days | $70-420 |
| Lead Gen | $10-25 | 14-28 days | $140-700 |
| Sales | $15-50 | 7-21 days | $105-1050 |
| Recapture | $5-10 | 14-21 days | $70-210 |
| Event | $10-30 | 7-14 days | $70-420 |

## Tracking & Pixel Events

Standard events to track:
- `PageView` — Any page visit
- `ViewContent` — Viewed offering/class page
- `Lead` — Submitted contact form or lead magnet
- `InitiateCheckout` — Started booking
- `Purchase` — Completed booking/payment
- `Schedule` — Booked a class
- `Contact` — Clicked WhatsApp/email

## References

See `references/meta-api-reference.md` for detailed API endpoints and parameters.
