# Config maintenance: this machine

Private companion to `SKILL.md`. Wins where the two differ.

## Paths
- Private repo: `~/code/claude-code-dotfiles-private`; its chezmoi config:
  `~/.config/chezmoi-private/chezmoi.toml`.
- Config log: `~/notes/claude-config-log.md`.
- State snapshot: `! chezmoi -S ~/code/claude-code-dotfiles-private -c
  ~/.config/chezmoi-private/chezmoi.toml add --create ~/.claude/projects/-home-jdoe-code/memory/*.md
  ~/notes/claude-config-log.md`.
- Private gitleaks terms config: `~/code/claude-code-dotfiles-private/gitleaks-personal.toml`.

## Smoke test (this machine)
- Check 9: session started in `~/code/acme`, repo `api`.
- Check 10b: `~/code/acme/api`.
