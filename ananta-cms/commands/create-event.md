---
description: Create a new event (Sound Bath, Workshop, Ceremony, Talk, Free Talk)
allowed-tools: Bash, Read, Write, Edit
argument-hint: "[event type] [title] on [date] at [time]"
---

Create a new event for the Ananta website.

Gather required info (ask if not provided): type (Sound Bath / Workshop / Ceremony / Talk / Free Talk), title (EN + ES), description (EN + ES), date (YYYY-MM-DD), time (HH:MM), place, and reserve link.

Process:

1. Read `src/data/events.json`
2. Generate a unique ID: `evt-<kebab-case-slug-from-english-title>`
3. Create the event object with bilingual content
4. If the user only provides one language, translate to the other using the Ananta content voice (warm, contemplative, sensory)
5. Generate a WhatsApp reserve link: `https://wa.me/50672511368?text=<URL-encoded-message>` with the event name pre-filled
6. Add to the events array
7. Run `node scripts/build.mjs --production` to verify
8. Commit: `content(events): add <event-title>`
9. Push to `dev`
