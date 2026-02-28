---
description: Create a new blog post (Mindfulness, Ritual, Meditation, Constellation, Astrology, Healing)
allowed-tools: Bash, Read, Write, Edit
argument-hint: "[type] [topic or title]"
---

Create a new blog post for the Ananta website.

Gather required info (ask if not provided): type (Mindfulness / Ritual / Meditation / Constellation / Astrology / Healing), title (EN + ES, or generate from topic), and topic/theme.

Process:

1. Read `src/data/blogs.json`
2. Generate `id` (`blog-<slug>`), `slug`, `date` (today), and `readingTime`
3. Write a full blog article (800–1200 words) in BOTH English and Spanish
4. Follow the Ananta writing style: literary, contemplative, motivational, yogic
5. Start with a vivid scene or question, weave personal reflection with universal wisdom, include practical takeaways, end with an invitation to practice
6. Use sensory language: breath, body, light, earth, water, sound
7. Use `**bold**` for emphasis, `\n\n` for paragraph breaks
8. Create a compelling excerpt (1-2 sentences) for both languages
9. Add to the blogs array
10. Run `node scripts/build.mjs --production` to verify
11. Commit: `content(blog): add <post-title>`
12. Push to `dev`
