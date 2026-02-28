---
description: Deploy the current dev branch to production by creating a PR to main
allowed-tools: Bash, Read, Write
---

Deploy the current `dev` branch to production:

1. Ensure the working directory is the `ananta-web` repo and you're on the `dev` branch
2. Run `node scripts/build.mjs --production` to verify the build succeeds
3. Push latest changes to `origin/dev`
4. Create a PR from `dev` → `main` with title "Deploy: $ARGUMENTS" (use today's date if no arguments given)
5. Use the GitHub API with the configured PAT to create the PR
6. Report the PR URL to the user and say: "PR created! Run `/approve` to merge and go live."
