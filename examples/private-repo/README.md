# Example private repo

The private companion to claude-code-dotfiles, filled with dummy data (user "jdoe", a made-up
"Acme" project). Copy this folder to a new **private** git repo and replace everything.

| Path | Installs to | Purpose |
| --- | --- | --- |
| `home/dot_config/chezmoi/private_chezmoi.toml` | `~/.config/chezmoi/chezmoi.toml` | data for the public templates |
| `home/dot_config/chezmoi-private/chezmoi.toml` | `~/.config/chezmoi-private/chezmoi.toml` | chezmoi config for this repo |
| `home/private_dot_claude/personal.md` | `~/.claude/personal.md` | personal rules, imported by the global CLAUDE.md |
| `home/code/CLAUDE.local.md.tmpl` | `~/code/CLAUDE.local.md` | rules for your projects |
| `home/code/acme/CLAUDE.md.tmpl` | `~/code/acme/CLAUDE.md` | one project's rules |
| `home/code/dot_claude/settings.local.json` | `~/code/.claude/settings.local.json` | coding plugins on for `~/code` sessions |
| `home/private_dot_claude/rules/acme-api-local.md` | `~/.claude/rules/` | project-specific doc links |
| `home/private_dot_claude/skills/acme-deploy/` | `~/.claude/skills/` | a project skill |
| `home/private_dot_claude/skills/config-maintenance/local.md` | beside the public skill | your paths and exceptions |
| `home/private_dot_claude/private_projects/-home-jdoe-code/memory/create_*` | memory folder | memory, created if missing, never overwritten |
| `home/private_dot_claude/private_projects/-home-jdoe/symlink_memory` | a link | share one memory folder across start folders |
| `home/notes/create_claude-config-log.md` | `~/notes/` | the config log (snapshot; edited live) |
| `gitleaks-personal.toml` | not installed | terms that must never reach the public repo |

The memory folder name is your home path with `/` replaced by `-`, plus `-code`.
Bootstrap steps are in the public repo's `docs/setup.md`.
