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
- Dockerfile reference: https://docs.docker.com/reference/dockerfile/; linter: hadolint (not
  installed), https://github.com/hadolint/hadolint
- Compose: https://docs.docker.com/compose/ (file reference: https://docs.docker.com/reference/compose-file/)
- Known-vulnerability scans: Trivy, https://trivy.dev/ (pass `--disable-telemetry` and
  `--skip-version-check`)
