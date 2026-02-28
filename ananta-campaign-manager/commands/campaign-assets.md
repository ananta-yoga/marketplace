---
description: Create and manage Canva assets for a campaign
allowed-tools: Read, Write, Edit, Bash, AskUserQuestion, TodoWrite
argument-hint: [campaign-slug]
---

Create visual assets for a campaign using the creative-director skill and Canva integration.

## Workflow

1. **Load Campaign** — Read the campaign config from `data/campaigns/{campaign-slug}.json`.
   If $ARGUMENTS is empty, list available campaigns from `data/campaigns/` and ask which one.

2. **Determine Required Assets** — Based on campaign type and channels, generate the asset checklist from the creative-director skill's asset-type tables.

3. **Check for Seed Images** — Ask if the user has seed images to upload. If yes:
   - Get the image URLs or file paths
   - Upload to Canva using `upload-asset-from-url`
   - Store the asset IDs for use in design generation

4. **Check Brand Kit** — Use `list-brand-kits` to see if the user has a Canva brand kit. If yes, ask if they want to apply it to the designs.

5. **Generate Designs** — For each required asset:
   - Build a design query using the prompt templates from `references/prompt-templates.md`
   - Incorporate campaign data (title, audience, message, brand voice)
   - Include seed image asset IDs if provided
   - Call `generate-design` with appropriate design_type
   - Present the candidates to the user
   - On approval, call `create-design-from-candidate`

6. **Export Assets** — For approved designs:
   - Export to PNG for social media (using `export-design`)
   - Export to PDF for print materials
   - Save export URLs to the campaign config

7. **Update Campaign File** — Add all asset references (Canva design IDs, export URLs) to the campaign JSON.

8. **Summary** — Show a table of all created assets with thumbnails and statuses.

Produce assets in the order defined by the creative-director skill's "Batch Asset Production" section.

Follow the naming convention: `{campaign-slug}_{channel}_{type}_{variant}_{date}`
