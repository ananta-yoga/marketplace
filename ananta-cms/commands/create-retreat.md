---
description: Create a new retreat with full detail page
allowed-tools: Bash, Read, Write, Edit
argument-hint: "[retreat name] [dates] [price]"
---

Create a new retreat for the Ananta website.

Gather required info (ask if not provided): name (EN + ES), dates, place, focus/tagline, description (2-3 paragraphs), price, benefits (4-6 items), what's included, activities, preparation tasks, and closing "receiving" message.

Process:

1. Read `src/data/retreats.json`
2. Generate `id` (`retreat-<slug>`) and URL-friendly `slug`
3. Create the full retreat object with all fields bilingual
4. If the user provides partial info, generate the rest in the Ananta content voice (warm, contemplative, sensory, inclusive)
5. Add to the retreats array
6. Run `node scripts/build.mjs --production` to verify
7. Commit: `content(retreats): add <retreat-name>`
8. Push to `dev`
