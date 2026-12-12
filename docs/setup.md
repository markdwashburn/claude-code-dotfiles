# Setup

## What you need

- Claude Code, with its sandbox working on your platform (see Claude Code's sandboxing docs).
- [chezmoi](https://www.chezmoi.io/install/) to install the files.
- `/usr/bin/python3` for the hooks and status line.
- For the cleanup review's lint step (optional): ShellCheck, Ruff, check-jsonschema,
  markdownlint-cli2, gitleaks, and Docker for lychee.

## Build your private repo

Copy `examples/private-repo/` to a new private git repo (e.g. `~/code/claude-code-dotfiles-private`)
and fill it in:

- `home/dot_config/chezmoi/private_chezmoi.toml`: the data for this repo's templates. Every
  key is used; keep the ones you don't need as empty lists.
- `home/dot_config/chezmoi-private/chezmoi.toml`: points chezmoi at the private repo.
- `home/private_dot_claude/personal.md`: who you are and rules about your own setup.
- `home/code/CLAUDE.local.md.tmpl`: rules for your projects under `~/code`.
- Project rules and skills, `settings.local.json` files where coding plugins should be on,
  memory and the config log, as in the example.
- `gitleaks-personal.toml` (not installed): terms that must never appear in a public repo.

Keep CLAUDE files named `*.md.tmpl` in both repos, so Claude doesn't load the repo copies as
instructions while working there.

## Install

```sh
# 1. Both repos side by side
git clone <this repo> ~/code/claude-code-dotfiles
git clone <your private repo> ~/code/claude-code-dotfiles-private

# 2. Private repo first: it installs the data file the public templates need
chezmoi -S ~/code/claude-code-dotfiles-private -c ~/.config/chezmoi-private/chezmoi.toml diff
chezmoi -S ~/code/claude-code-dotfiles-private -c ~/.config/chezmoi-private/chezmoi.toml apply

# 3. Then this repo (its source dir comes from the data file)
chezmoi diff
chezmoi apply

# 4. Check
python3 -I ~/notes/tools/check-path-guards     # "path guards OK"
```

On a new machine it reports `~/.config/gh` and `~/.config/git` as STALE until gh and git
have been set up; that's expected.

Then install the plugins named in your `enabledPlugins` with `/plugin`, and run the smoke test
from the `config-maintenance` skill in a new session.

## Day to day

- Change a config file by editing it in the repo that owns it, then `chezmoi diff` and
  `chezmoi apply` (private repo with `-c ~/.config/chezmoi-private/chezmoi.toml`).
- New repo under `~/code`: add it to `guards.repos` in the data file and apply.
- Memory and the config log are state: edited live, and installed with chezmoi's `create_`
  prefix (created when missing, never overwritten). Snapshot them into the private repo on a
  cadence: `chezmoi add --create <paths>`, then `chezmoi status` (`DA` means deleted live:
  `chezmoi forget` it), then commit.
- Before pushing this repo, run the privacy review in the `config-maintenance` skill and
  `gitleaks detect --no-git --source . --config <your gitleaks-personal.toml>`.
