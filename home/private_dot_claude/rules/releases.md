---
paths:
  - "**/CHANGELOG.md"
  - "**/VERSION"
---
# Release sources

Read the page for the topic, not memory.
- Semantic Versioning 2.0.0: https://semver.org/spec/v2.0.0.html
- Changelog format: Keep a Changelog 1.1.0, https://keepachangelog.com/en/1.1.0/
- Release automation: a CI job that releases the newest changelog version when no
  release exists yet needs only the built-in token; release-please (release pull
  requests) needs an app or personal token for CI to run on them; semantic-release
  derives versions from commit messages.
- GitHub immutable releases: once published, a release's tag can't be moved or
  deleted and its name can never be reused; attach files to a draft before
  publishing; check one with `gh release verify <tag>`.
