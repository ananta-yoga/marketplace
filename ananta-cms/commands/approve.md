---
description: Approve and merge the latest PR from dev to main, triggering production deploy
allowed-tools: Bash, Read
---

Approve and merge the latest deploy PR:

1. Use the GitHub API to list open PRs targeting `main` in `ananta-yoga/ananta-web`
2. Show the PR title, number, and changed files to the user
3. Ask the user to confirm the merge
4. On confirmation, merge the PR using the GitHub API (merge commit strategy)
5. Report: "Deployed! Site will be live at https://ananta-yoga.github.io/ananta-web/ in ~2 minutes"
