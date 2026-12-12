# claude-code-dotfiles

My Claude Code configuration: the instructions, settings, hooks, rules and skills that shape
how Claude Code works on my machine. It's published as a working example of a setup that is
safe by default, cheap on context, and easy to keep in order.

The repo is a [chezmoi](https://www.chezmoi.io/) source. Personal details (names, projects,
paths, the list of guarded repos) live in a separate private repo and fill the templates here
at install time, so the same files work for anyone. `examples/private-repo/` shows what that
private repo looks like, with dummy data.

## What it does

- **Sandbox first.** Bash runs in Claude Code's sandbox with no unsandboxed fallback.
  Commands that could lose work or reach the network (`git push`, `gh`, `rm`, `git reset`, …)
  always ask. The one tool allowed outside the sandbox must also match an ask rule.
- **Write-protected config.** Claude can't edit its own settings, instructions or tools.
  Changes are drafted in this repo, shown as `chezmoi diff`, and applied by me.
- **Path guards.** Every repo's `.claude`, `.git/hooks` and `.git/config` are write-protected,
  so a sandboxed command can't plant a hook or project setting. A SessionStart hook
  (`check-path-guards`) reports repos without guards and guards without repos; another
  (`check-launch-dir`) warns when a session starts outside the expected folders.
- **Official sources first.** Before assuming how a tool behaves, Claude reads the code, then
  the project's docs, then the tool's official docs. Path-scoped rules put the right doc links
  in context only when a matching file is opened.
- **Small, current memory.** Memory holds state, decisions with reasons and pointers, each
  with a date and the command that re-checks it. Standing rules go in CLAUDE.md, procedures in
  a skill.
- **A maintenance procedure.** The `config-maintenance` skill covers making changes, a
  periodic cleanup review, a privacy review before publishing, and a 10-check smoke test after
  each Claude Code update.

The reasons behind these choices are in [docs/design.md](docs/design.md).

## Layout

```text
home/                          installed into ~ by chezmoi (.chezmoiroot)
  private_dot_claude/CLAUDE.md.tmpl      global instructions (imports ~/.claude/personal.md)
  private_dot_claude/settings.json.tmpl  permissions, sandbox, hooks, status line
  private_dot_claude/rules/              doc links per file type (path-scoped)
  private_dot_claude/skills/config-maintenance/
  code/CLAUDE.md.tmpl            rules for everything under ~/code
  code/dot_claude/settings.json.tmpl   git guards for each repo
  notes/tools/                   SessionStart hooks, status line, lint config
docs/                          design notes and setup
examples/private-repo/         the private companion repo, with dummy data
```

The config expects code under `~/code` and its tools under `~/notes/tools`.

## Using it

See [docs/setup.md](docs/setup.md): install chezmoi, build your private repo from the
example, apply both. The instructions are written in my voice ("ask me", "I'd rather…"):
rewrite "Working with me" and anything else that doesn't fit how you work.

## License

MIT, see [LICENSE](LICENSE).
