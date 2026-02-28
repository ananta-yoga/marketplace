---
name: creative-director
description: >
  This skill should be used when the user asks to "create campaign assets",
  "design posts for Instagram", "make a Facebook banner", "create WhatsApp images",
  "design a brochure", "generate campaign visuals", "create Canva designs",
  "magic write", or needs help with any visual asset creation for marketing campaigns.
  Also trigger on "crear diseños", "diseñar posts", "assets creativos",
  "banner publicitario", "brochure", or "imágenes para campaña".
version: 0.1.0
---

# Creative Director — Campaign Asset Production

Orchestrate the creation of all visual assets for marketing campaigns using Canva integration. This skill manages the full creative pipeline from brief to published assets.

## Asset Types by Channel

### Instagram
| Asset | Canva Type | Dimensions | Notes |
|-------|-----------|------------|-------|
| Feed Post | instagram_post | 1080×1080 | Square, high-impact visual |
| Story | your_story | 1080×1920 | Vertical, ephemeral |
| Reel Cover | custom 1080×1920 | 1080×1920 | Thumbnail for reels |
| Carousel | instagram_post | 1080×1080 | Multiple slides |

### Facebook
| Asset | Canva Type | Dimensions | Notes |
|-------|-----------|------------|-------|
| Feed Post | facebook_post | 1200×630 | Landscape preferred |
| Cover Photo | facebook_cover | 820×312 | Banner at top of page |
| Event Cover | custom 1920×1005 | 1920×1005 | For event pages |
| Ad Image | custom 1200×628 | 1200×628 | For paid campaigns |

### WhatsApp
| Asset | Canva Type | Dimensions | Notes |
|-------|-----------|------------|-------|
| Status Image | your_story | 1080×1920 | Vertical format |
| Catalog Image | custom 1080×1080 | 1080×1080 | Product catalog |
| Message Image | custom 800×800 | 800×800 | For broadcast messages |

### Print/PDF
| Asset | Canva Type | Notes |
|-------|-----------|-------|
| Flyer | flyer | A5 or Letter size |
| Brochure | document | Multi-page |
| Poster | poster | For venue display |

## Creative Workflow

When producing campaign assets:

1. **Load Campaign Data** — Read the campaign JSON to understand goals, audience, brand voice
2. **Generate Creative Brief** — Define visual direction, messaging, CTA for each asset
3. **Create Seed Images** — If the user provides seed images, upload them to Canva first using `upload-asset-from-url`
4. **Generate Designs** — Use `generate-design` with detailed queries incorporating brand voice and campaign message
5. **Review with User** — Show thumbnails and get approval
6. **Create from Candidate** — Use `create-design-from-candidate` to finalize approved designs
7. **Export** — Export in required formats using `export-design`
8. **Catalog** — Save asset references to the campaign data file

## Canva Integration Tools

Use these Canva MCP tools for asset creation:

- `generate-design` — AI-powered design generation (primary tool)
- `create-design-from-candidate` — Convert candidate to editable design
- `upload-asset-from-url` — Upload seed images for use in designs
- `start-editing-transaction` → `perform-editing-operations` → `commit-editing-transaction` — Edit existing designs
- `export-design` — Export to PNG, JPG, PDF
- `search-designs` — Find existing designs to reuse
- `list-brand-kits` — Apply brand kits for consistency
- `resize-design` — Adapt designs for different channels

## Brand Guidelines (Ananta Defaults)

These are the default brand parameters. Override with custom brand data when available.

**Color Palette:**
- Primary: Deep teal (#1A5F6A)
- Secondary: Warm gold (#C8A951)
- Accent: Soft lavender (#B8A9C9)
- Background: Warm cream (#F5F0E8)
- Text: Charcoal (#2D2D2D)

**Typography:**
- Headlines: Elegant serif (Playfair Display style)
- Body: Clean sans-serif (Lato or Open Sans style)

**Visual Style:**
- Warm, inviting, natural tones
- Soft gradients and organic shapes
- Lifestyle imagery: real people in yoga/meditation
- Plenty of white space
- Minimal text on images (let visuals breathe)

**Tone of Voice for Visuals:**
- Welcoming, not intimidating
- Spiritual but accessible
- Professional but warm
- Community-focused

## Design Query Templates

When calling `generate-design`, construct queries using this pattern:

```
"Create a [asset_type] for [brand_name].
Theme: [campaign_message].
Style: [visual_style].
Colors: [color_palette].
Include: [key_elements].
Text: [headline_and_cta].
Audience: [target_audience_description]."
```

## Batch Asset Production

For campaign launches, produce assets in this order:
1. Hero image (main campaign visual) — Facebook ad + Instagram post
2. Story/vertical variants — Instagram Story + WhatsApp Status
3. Supporting visuals (3-5 variants) — Carousel slides or ad variations
4. Cover images — Facebook event cover, page cover update
5. Print materials if needed — Flyer, poster for venue

## Asset Naming Convention

`{campaign-slug}_{channel}_{type}_{variant}_{date}`

Example: `spring-launch_ig_post_01_20260301`

## References

See `references/design-specs.md` for detailed specifications per platform.
See `references/prompt-templates.md` for pre-built Canva generation prompts by campaign type.
