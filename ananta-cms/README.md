# Ananta CMS Plugin

AI-powered content management system for the **Ananta Yoga & Meditation** website. Manage your entire website through natural language commands — create events, write blog posts, edit any section, and deploy to production.

## What It Does

This plugin turns Claude into a full CMS for the Ananta website. It understands the brand voice (warm, contemplative, yogic), handles bilingual English/Spanish content automatically, and follows the gitflow deployment process.

## Commands

### Deployment
- `/deploy` — Create a PR from dev to main for production deployment
- `/approve` — Merge the latest PR and push live

### Site Editing
- `/edit-calendar` — Update the weekly class schedule
- `/edit-studio` — Edit "The Studio" home page section
- `/edit-offerings` — Edit yoga, meditation, and sound offerings
- `/edit-space` — Manage the studio photo carousel
- `/edit-testimonials` — Add or edit community testimonials
- `/edit-footer` — Update footer info (address, hours, social links)

### Content Creation
- `/create-event` — Create a new event (Sound Bath, Workshop, Ceremony, etc.)
- `/create-retreat` — Create a new retreat with full detail page
- `/create-blog` — Write a new blog post in the Ananta voice

## Skills

- **Web Management** — Activated when you mention deploying, editing sections, or updating the site
- **Web Content** — Activated when you mention creating events, retreats, or blog posts

## Requirements

- Access to the `ananta-yoga/ananta-web` GitHub repository
- GitHub PAT configured for authentication
- Node.js available for build verification

## Website

- **Live site**: https://ananta-yoga.github.io/ananta-web/
- **Repository**: github.com/ananta-yoga/ananta-web
