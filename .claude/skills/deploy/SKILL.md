---
name: deploy
description: Commit the current changes in Flows and push, which deploys main to Vercel. Use when the user says "deploy", "commit and deploy", "commit and push", "ship it" or "push this" in this project.
---

# Deploy Flows

Asking for this is the user's go-ahead to commit and push: don't ask again.

1. `git status --short` and `git diff --stat`. Nothing to commit: say so and stop.
2. If project files changed, refresh the project description in README so it lands in the same commit.
3. Look at the untracked files, then stage with `git add -A`. Leave out secrets (`.env*`, tokens, keys) and unrelated large files, and name what you left out.
4. Write the message from the staged diff in the repo's style (`git log --oneline -5`): Conventional Commits prefix, short body with what and why.
5. Push the current branch. `main` goes to production at https://flows-nu.vercel.app/, any other branch gets a preview: say which one it was.
6. Report the commit hash, subject, and what was deployed.

If the push is rejected, pull with rebase and retry once. If that fails, report the conflict. Never force-push.

This skill doesn't run builds or tests.
