---
description: Edit the weekly class schedule (add, remove, or modify classes)
allowed-tools: Bash, Read, Write, Edit
---

Edit the weekly class schedule:

1. Read `src/data/schedule.json` from the `ananta-web` repo
2. Show the current schedule to the user in a clear, readable format
3. Ask what changes they want (add / remove / modify classes)
4. Update the JSON file maintaining the bilingual `{ "en": "...", "es": "..." }` format
5. Run `node scripts/build.mjs --production` to verify the build
6. Stage and commit: `content(schedule): $ARGUMENTS`
7. Push to `dev` and tell the user: "Schedule updated. Run `/deploy` when ready to go live."
