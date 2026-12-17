---
paths:
  - "**/*.go"
  - "**/go.mod"
---

# Go sources

Read the page for the topic, not memory.
- Style: Go Code Review Comments, https://go.dev/wiki/CodeReviewComments ; Google Go Style
  Guide, https://google.github.io/styleguide/go/ (decisions and best practices); doc
  comments, https://go.dev/doc/comment . Effective Go dates from 2009 and isn't updated:
  follow it only where the newer guides agree.
- Layout: https://go.dev/doc/modules/layout
- Security: https://go.dev/doc/security/best-practices (govulncheck, fuzzing, vet, race
  detector), plus the OWASP cheat sheet for the topic.
- Checks: gofmt, `go vet ./...`, `go test ./...` (runs fuzz tests' seed inputs too).
  govulncheck queries https://vuln.go.dev, so it stays out of offline test suites.
- In containers: `GOTOOLCHAIN=local` (no toolchain downloads), `go telemetry off`, and
  `CGO_ENABLED=0` with `-trimpath` for static binaries.
