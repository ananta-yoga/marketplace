# Content JSON Schemas

## Event Structure

```json
{
  "id": "evt-full-moon-sound-bath",
  "type": "Sound Bath",
  "title": { "en": "Full Moon Sound Bath", "es": "Baño de Sonido de Luna Llena" },
  "description": { "en": "...", "es": "..." },
  "date": "2026-04-15",
  "time": "19:00",
  "place": { "en": "Ananta Studio", "es": "Estudio Ananta" },
  "reserveLink": "https://wa.me/50672511368?text=I%20want%20to%20reserve%20for%20Full%20Moon%20Sound%20Bath"
}
```

**Event types**: Sound Bath, Workshop, Ceremony, Talk, Free Talk

**ID format**: `evt-<slug>` (kebab-case from English title)

## Retreat Structure

```json
{
  "id": "retreat-<slug>",
  "slug": "<url-slug>",
  "name": { "en": "...", "es": "..." },
  "dates": { "en": "March 14–16, 2026", "es": "14–16 de marzo, 2026" },
  "place": { "en": "...", "es": "..." },
  "focus": { "en": "...", "es": "..." },
  "description": { "en": "...", "es": "..." },
  "price": "$350 USD",
  "benefits": { "en": ["..."], "es": ["..."] },
  "includes": { "en": ["..."], "es": ["..."] },
  "activities": { "en": ["..."], "es": ["..."] },
  "tasks": { "en": ["..."], "es": ["..."] },
  "receiving": { "en": "...", "es": "..." }
}
```

**ID format**: `retreat-<slug>`

## Blog Post Structure

```json
{
  "id": "blog-<slug>",
  "slug": "<url-slug>",
  "type": "Mindfulness",
  "title": { "en": "...", "es": "..." },
  "date": "2026-02-27",
  "readingTime": { "en": "6 min read", "es": "6 min de lectura" },
  "excerpt": { "en": "...", "es": "..." },
  "content": { "en": "Full article text...", "es": "Texto completo del artículo..." }
}
```

**Blog types**: Mindfulness, Ritual, Meditation, Constellation, Astrology, Healing

**Blog writing guidelines**:
- Start with a vivid scene or question that draws the reader in
- Weave personal reflection with universal wisdom
- Include practical takeaways the reader can apply today
- End with an invitation to practice or reflect
- Use sensory language: breath, body, light, earth, water, sound
- Avoid jargon — make yoga philosophy accessible
- Write as if speaking to a friend on a quiet morning
- Length: 800–1200 words per language
- Use `**bold**` for emphasis, `\n\n` for paragraphs
