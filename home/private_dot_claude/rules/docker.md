---
paths:
  - "**/Dockerfile*"
  - "**/*compose*.yml"
  - "**/*compose*.yaml"
  - "**/.dockerignore"
---
# Docker sources

Read the page for the topic, not memory.
- Docker: https://docs.docker.com/build/building/best-practices/
- Dockerfile reference: https://docs.docker.com/reference/dockerfile/; linter: hadolint,
  https://github.com/hadolint/hadolint, run offline in Docker (`hadolint/hadolint`).
  Give `USER` a numeric ID (DL3066).
- Compose: https://docs.docker.com/compose/ (file reference: https://docs.docker.com/reference/compose-file/)
- Known-vulnerability scans: Trivy, https://trivy.dev/ (pass `--disable-telemetry` and
  `--skip-version-check`). `--skip-db-update` fails unless `--cache-dir` already holds
  the database (under `<dir>/db/`); `trivy config` rejects it. Record the flags with
  every count, so later scans compare like with like.
- Headless browsers (Chromium) in containers: each thread counts toward `pids_limit`;
  100 is too low (peaks above 100 seen), 256 works.
