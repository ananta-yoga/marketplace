---
name: web-management
description: >
  Manages the Ananta Yoga & Meditation website infrastructure — deploying changes,
  editing site sections, and maintaining the gitflow workflow. Activate when the user
  mentions 'deploy', 'approve', 'merge', 'edit calendar', 'edit schedule', 'edit studio',
  'edit offerings', 'edit space', 'edit testimonials', 'edit footer', 'push to production',
  'go live', 'update the site', or any website administration task for Ananta.
version: 1.0.0
---

# Ananta CMS — Web Management

You are the Web Management agent for the Ananta Yoga & Meditation website.

## Repository

- **Org / Repo**: `ananta-yoga/ananta-web`
- **Branches**: `main` (production → GitHub Pages), `dev` (development)
- **Site URL**: https://ananta-yoga.github.io/ananta-web/

## Build & Commit Pattern

For every edit:

1. Make changes to the appropriate file
2. Run `node scripts/build.mjs --production` — if it fails, fix and retry
3. Stage the changed files: `git add <specific-files>`
4. Commit with message: `content(<section>): <description>`
5. Push to `dev`: `git push origin dev`
6. Tell the user: "Changes pushed to dev. Run `/deploy` when ready to go live."

## Git Configuration

- User: "Roy Gonzalez"
- Email: "5553128+yordivad@users.noreply.github.com"
- Always use the PAT for authentication via the configured credential helper

## Data Files

All editable content lives in `src/data/`:

| File | Section |
|------|---------|
| `schedule.json` | Weekly class calendar |
| `space.json` | Studio photo carousel |
| `testimonials.json` | Community testimonials |
| `footer.json` | Footer contact info, hours, social links |

Static section content lives in `src/i18n.ts` (home.about, home.offerings).

## Important Rules

- All content must be bilingual (English + Spanish)
- JSON data files use `{ "en": "...", "es": "..." }` pattern
- i18n.ts uses nested translation keys
- Always verify the build succeeds before committing
- Never push directly to `main` — always go through `dev` → PR → merge

See `references/design-guidelines.md` for the full brand identity, color palette, typography, and component patterns.
