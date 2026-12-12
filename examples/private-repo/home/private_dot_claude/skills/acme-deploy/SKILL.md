---
name: acme-deploy
description: How to deploy the Acme API and web app. Use for any Acme deploy, rollback or release question.
---

# Acme deploys

1. Tag the release on `main` (bare SemVer).
2. Give the user the deploy command as a `!` line; never run it yourself.
3. After the deploy, check the health endpoint and report the result.
