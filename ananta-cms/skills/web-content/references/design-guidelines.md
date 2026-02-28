# Ananta Yoga & Meditation — Website Design Guidelines

## Brand Identity

**Name**: Ananta Yoga & Meditation
**Tagline**: "Where the infinite begins."
**Location**: Costa Rica
**Languages**: English (primary), Spanish

## Color Palette

| Role | Hex | Name | Usage |
|------|-----|------|-------|
| Background | `#DCD7CD` | Warm Linen | Page backgrounds, large surfaces |
| Light Surface | `#F5F1E8` | Parchment | Header, footer, cards |
| Dark Green | `#2A441F` | Forest Deep | Primary headings, active nav, CTAs |
| Olive | `#6B7A52` | Sage | Secondary text, subtle labels |
| Forest | `#4A5C35` | Moss | Body text in nav, secondary elements |
| Warm Accent | `#B29476` | Clay | Borders, dividers (at 30% opacity) |
| Dark Text | `#1A1508` | Earth Dark | Primary body text |
| Dark Alt | `#3B3322` | Charcoal Earth | Alternative dark text |

## Typography

- **Headings**: Uppercase tracking `0.26em–0.32em`, sizes from `text-sm` to `text-4xl`
- **Body**: Regular weight, `leading-relaxed` for readability
- **Section Labels**: `text-xs uppercase tracking-[0.2em]` in olive/sage tones
- **Navigation**: `text-xs uppercase tracking-[0.2em]` in forest green

## Layout Principles

- **Max width**: `max-w-6xl` (1152px) centered with `mx-auto`
- **Padding**: `px-4 md:px-6 lg:px-8` responsive horizontal padding
- **Sections**: Generous vertical padding `py-16 md:py-24`
- **Grid**: Responsive grids `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`
- **Spacing**: Spacious, breathing layouts — never cramped

## Component Patterns

### Cards
- Background: `bg-[#F5F1E8]`
- Border: `border border-[#B29476]/20`
- Border radius: `rounded-lg` or `rounded-xl`
- Padding: `p-6`

### Buttons
- **Primary CTA**: `bg-[#2A441F] text-[#F5F1E8]` with hover darkening
- **Secondary CTA**: Border style with forest green text
- **Shape**: `rounded-full` for pill buttons, `rounded-lg` for rectangular

### Navigation
- Fixed header with backdrop blur: `bg-[#F5F1E8]/90 backdrop-blur-sm`
- Active state: bottom border + darker text color
- Language toggle: Pill-shaped EN/ES switcher

## Content Voice

### English
- Spacious, unhurried prose
- Sensory language: breath, texture, light, earth
- Inclusive and trauma-sensitive
- "Your practice, your pace" energy

### Spanish
- Slightly more poetic
- Inclusive language: sostenida/o, nueva/o
- Emotional adaptation, not literal translation

## Technical Stack

- **Framework**: React 18 + TypeScript
- **Routing**: react-router with HashRouter (`#/path`)
- **Styling**: Tailwind CSS 3 with custom color palette
- **i18n**: i18next / react-i18next
- **Build**: esbuild with PostCSS/Tailwind
- **Deployment**: GitHub Pages via GitHub Actions
- **Repository**: github.com/ananta-yoga/ananta-web

## Gitflow

- `main` → Production (auto-deploys to GitHub Pages)
- `dev` → Development (build validation only)
- Commit format: `content(<section>): <description>` for content changes
- Commit format: `feat: <description>` for features
- Commit format: `fix: <description>` for bug fixes

## WhatsApp Integration

- Number: +50672511368
- Link: `https://wa.me/50672511368?text=<URL-encoded-message>`
- Used for: class booking, event reservations, retreat inquiries
