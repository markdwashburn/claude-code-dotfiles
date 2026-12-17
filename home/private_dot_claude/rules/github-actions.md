---
paths:
  - "**/.github/workflows/*.yml"
  - "**/.github/workflows/*.yaml"
  - "**/.github/dependabot.yml"
---
# GitHub Actions sources

Read the page for the topic, not memory.
- Workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- Security hardening (pin actions to full commit SHAs, read-only token, no
  `pull_request_target`): https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- Dependabot options: https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference
- Linters, run offline in Docker: actionlint (correctness, with ShellCheck),
  https://github.com/rhysd/actionlint; zizmor (security), https://docs.zizmor.sh/
