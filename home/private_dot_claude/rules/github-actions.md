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
- Dependabot's cooldown needs the registry's publish date; some registries (ghcr.io)
  don't give one, so it's skipped there with a warning: check the release date by hand.
- Events from the built-in `GITHUB_TOKEN` (tags, releases, pushes) don't start other
  workflows, and pull requests it opens get runs that wait for approval; tools that rely
  on them (release-please) need an app or personal token:
  https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow
- `concurrency` with `cancel-in-progress: true` also cancels runs on the default
  branch, release jobs included: cancel only on pull requests
  (`${{ github.event_name == 'pull_request' }}`).
- docker/build-push-action uploads a build-record artifact with each run, public on a
  public repo; turn it off with `DOCKER_BUILD_RECORD_UPLOAD: false`.
