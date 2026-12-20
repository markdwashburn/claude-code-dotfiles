---
name: config-maintenance
description: Procedure for changing or reviewing the Claude Code config on this machine (settings.json, permissions, sandbox, hooks, plugins, CLAUDE.md files, rules, skills, memory layout, tools in ~/notes/tools, the dotfiles repos), logging config steps, running the post-update smoke test, and the periodic cleanup review. Use whenever a task changes or reviews any of these, or after a Claude Code update.
---

# Config maintenance

The guardrails are in `~/.claude/CLAUDE.md` › Claude config and › Working with me (what may change,
approval for each config change or hook, one decision per question). This skill is the
procedure. If `local.md` exists beside this file, read it too: it holds this machine's paths,
projects and exceptions, and wins where the two differ.

## Where things go
- The config lives in two chezmoi source repos; each live file belongs to exactly one:
  - public `~/code/claude-code-dotfiles` (`.chezmoiroot` = `home`): generic rules, settings
    templates, this skill, tools. Must stay free of anything personal (see "Publishing").
  - private repo (path in `local.md`), with its own chezmoi config: personal rules, project
    rules and skills, snapshots of memory and the config log, and the data file
    `~/.config/chezmoi/chezmoi.toml` that fills the public templates.
- Config is repo-first: edit the source in its repo, then apply. State (memory, the config
  log and its archive) is live-first: Claude edits the live files, and the private repo keeps
  `create_` snapshots, refreshed on a cadence (see "State snapshot").
- `~/.claude/CLAUDE.md`: rules for all work. Personal parts sit in `~/.claude/personal.md`,
  imported with `@~/.claude/personal.md` (user-level imports load without a dialog).
- `~/code/CLAUDE.md`: always loaded (sessions start in `~/code` or below): GitHub work, docs
  for people. Machine- and project-specific parts: `~/code/CLAUDE.local.md` (loads from the
  start folder and its parents, like CLAUDE.md).
- Rules and skills go at user level (`~/.claude/rules`, `~/.claude/skills`): a session started
  in a subfolder (e.g. a repo under `~/code`) doesn't load `~/code/.claude`, only the
  CLAUDE.md files above it. Path-scoped user rules load only when Claude reads or edits a
  matching file; their globs are relative to the session's start folder, so start them with
  `**/`.
- Memory keeps state, decisions with their reasons, and pointers; standing rules go in a
  CLAUDE.md, procedures in a skill.
- In the repos, CLAUDE files are named `*.md.tmpl`, so Claude doesn't load the repo copy as
  nested instructions while working there.

## Scope of settings
- Permission rules live only in `~/.claude/settings.json` (template in the public repo; extra
  rules from the data file). Settings and hooks stay user-level; instructions may be
  per-project.
- Plugins: coding plugins are off in user `enabledPlugins` and on in the git-ignored
  `.claude/settings.local.json` of each folder where coding sessions start (owned by the
  private repo). A parent folder's file doesn't apply to sessions started below it.
- Repo guards: each repo's `.claude` is in user `sandbox.filesystem.denyWrite`; its
  `.git/hooks` and `.git/config` are in `~/code/.claude/settings.json`. Both come from one
  list, `guards.repos` in the data file. When a repo is cloned or created under `~/code`, add
  it there, then `chezmoi diff`, apply and run `python3 -I ~/notes/tools/check-path-guards`
  (should print "path guards OK"). Session folders that aren't repos go in
  `guards.sessionFolders`, folders outside `~/code` in `guards.otherFolders` (check-path-guards
  scans only `~/code`). SessionStart hooks run check-path-guards (`--hook`) and
  check-launch-dir, which warns when a session starts outside `launchRoots`.

## Making a change
1. Live config files are write-protected from Claude: edit the source in the repo that owns
   the file (public for generic text, private for personal), never the live file.
2. Show what will change. First `git -C <repo> status --short` and `git -C <repo> diff HEAD`
   for both repos: every uncommitted change must be one this session made and showed. Report
   anything else (another session, a sandboxed command) and don't apply until the user has
   decided about it. Then `chezmoi diff` (public), and with `-c` the private repo's config
   for the private one. Explain it; ask with AskUserQuestion, one decision per question,
   recommended option first, each question self-contained.
3. Before applying, `chezmoi status` for both repos: settle drift (below) and deleted memory
   (step 6) first, since under `!` either stops the whole apply, not just that file.
   The user applies with `!` lines: private repo first, then public. chezmoi asks before
   overwriting a file changed outside it: that is drift (below), not a reason to `--force`.
   Under `!` it can't ask and stops ("could not open a new TTY"). Once `chezmoi diff` shows
   only the reviewed change for that file, apply it alone with `apply --force <file>`.
4. Verify: `chezmoi verify` for both repos (exit 0), plus the check the change needs.
5. Commit in the repo (a local branch commit needs no approval); pushes are the user's `!`
   lines. Every config change that touches a repo ends with a push of that repo: the public
   one after "Publishing", the private one together with a state snapshot (below).
6. Memory files change only with Write and Edit; deleting one needs the user's `gio trash`
   line (`gio` doesn't take `--`: start paths that begin with `-` with `./`).
   Before a private apply, run `chezmoi status` with the private config: a memory file marked
   `DA` was deleted live, and the apply would bring it back; `chezmoi forget --force` it first.
7. If the change renames, replaces or retires anything (tool, script, command, MCP tool, file,
   folder, data key), grep both repos, every CLAUDE.md, skill, rule, memory and the log's
   "Current state" for the old name and fix each mention in the same step.
8. Check the size budgets (below); if a change breaks one, say so and propose a trim.
9. Log the step (see "Config log").

## Drift
Claude Code writes `~/.claude/settings.json` itself (`/plugin`, `/config`, some prompt
choices). `chezmoi diff` then shows a difference. For each one, ask the user: copy it into the
data file or template, or let the repo version win at the next apply. Check at every cleanup
review.

## State snapshot
Memory and the config log change often, so the private repo copies them on a cadence, not on
every change: at each cleanup review, with every private config push (step 5), and when the
user asks. When no private config change needs pushing, memory and log changes wait for the
next scheduled snapshot. Between snapshots, recent state exists only on this machine. With
the private config:
1. The user runs `chezmoi add --create` (it writes chezmoi's state, which the sandbox can't) on
   the memory files (`*.md`, not the folder: it can hold Claude Code's `.claude/` tracking
   folder) and the log files (paths in `local.md`). It copies edited files and adds new ones.
   (`re-add` skips `create_` files.)
2. `chezmoi status`: `DA` entries were deleted live; `chezmoi forget --force` each.
3. Show `git -C <private repo> diff --stat`, commit, and give the user the private push line.

## Publishing (public repo)
Before any push of the public repo, read every changed file and flag anything that could apply
to the user specifically, not only secrets: real project, organization or product names,
PR/issue numbers, their stack and vendors, machine state and dates, folder names that reveal
projects, and references to private files. When unclear, lean toward privacy. Then run
`gitleaks detect --no-git --source ~/code/claude-code-dotfiles` with the private terms config (path
in `local.md`).

## Keeping it clean
- Size budgets (flag and propose a trim; they don't block): each CLAUDE.md at most 150 lines;
  each `MEMORY.md` about 30 one-line entries; each memory file about 3 KB; the config log
  about 40 KB.
- Log: at each cleanup review, move the full text of steps logged before the previous review
  to the log archive under a dated heading, verbatim, and leave one pointer line in the log.
  First make sure their lessons that still apply are in this skill or "Current state".
  Lose nothing: take a state snapshot first, so git holds the log as it was, and copy the log
  to `$TMPDIR`. After the move, `comm -23 <(sort -u <copy>) <(sort -u <log> <archive>)` must
  print nothing (every old line is still in the log or the archive).
- Where things go when saved: global CLAUDE.md › Claude config (rule, not memory; dates on state).

## Cleanup review
Run when the user asks, or offer it once the "Next cleanup review" date in `MEMORY.md` has
passed. Steps:
1. Inventory: each CLAUDE.md (lines against budget), rules, skills, settings, each memory folder
   (count, size, files over budget), project folders under `~/.claude/projects` with no recent
   sessions, stray `*.bak-*` files, untracked CLAUDE.md files in repos. Also list what changed
   since the last review: log steps added since then, and files modified since its date.
2. Drift: `chezmoi diff` for both repos; settle each difference (see "Drift").
3. Sort the memories: look for user decisions and words like "always", "never", "don't";
   check each against the CLAUDE.md files and skills. A standing rule moves to a CLAUDE.md, a
   procedure to a skill; a rule already there is cut from memory. State, decisions with reasons
   and pointers stay; stale text is fixed or deleted. Drop items whose "review after" date has
   passed, after checking them.
4. Check facts against their sources: repos' default branch, tags and docs; GitHub through the
   user's read-only `!` lines; live MCP tool names; every path and `[[link]]` in memory; skill
   copies against upstream (`git ls-remote`).
5. Check config text against reality: every tool, script, hook and command named in CLAUDE.md,
   skills and the log still exists under that name; run `check-path-guards`; look for session
   folders without a guard.
6. Lint:
   - `check-jsonschema --no-cache --schemafile https://json.schemastore.org/claude-code-settings.json`
     on the settings files (Bash with `allowed_domains` json.schemastore.org and
     www.schemastore.org; the schema can lag new CLI releases).
   - Links: copy the CLAUDE.md files, skills and rules into one scratchpad folder; the user runs
     `! docker run --rm -v <folder>:/input:ro lycheeverse/lychee --no-progress --max-concurrency 1 '/input/*.md'`
     (one request at a time; a 429 is unchecked, not broken).
   - `markdownlint-cli2 --config ~/notes/tools/claude-config.markdownlint-cli2.jsonc` on the same
     files plus memory; `shellcheck` and `ruff check --no-cache` on `~/notes/tools`;
     skill-creator's `quick_validate.py` on our own skills.
   - Optional: claude-md-improver's checklist (built for codebase CLAUDE.md files: use only its
     conciseness and currency checks).
7. State snapshot (see "State snapshot").
8. Propose one batch per file (self-contained questions), change it as in "Making a change",
   then log one step and give the user a `gio trash` line for any backups.
9. Set the next date in `MEMORY.md` and the log's "Current state": 2 weeks while the log gains
   10 or more steps a week, 4 weeks once a review finds fewer than 5 fixes.

## Permission and sandbox details
- Ask-rule patterns end in `*` with no space before it (`git *push*`), or bare commands won't
  match. Every command in `sandbox.excludedCommands` must also match an ask rule.
- Don't propose `autoAllowBashIfSandboxed: true` or allow rules for anything that can write,
  delete, or send data off the machine.
- Use `git switch` for branch changes (`git checkout` prompts). Don't use acceptEdits mode.
- At a prompt the user answers plain Yes ("don't ask again" writes a `.claude/settings.local.json`);
  for a session-only allow, launch with `claude --allowedTools "<tool>"`.
- The sandbox shows missing protected config paths as /dev/null devices and existing ones as
  read-only files; check whether one really exists with a `!` command. Never stage or commit
  them (stage files by name).

## Testing config changes
- Tests write nothing real: read-only checks, commands whose prompt the user denies, or a
  dry run into a fake home (`chezmoi -c <test config> -S <repo> -D $TMPDIR/home apply`). For
  each test prompt, tell the user what to answer, and explain why each test is safe.
- Throwaway dirs under $TMPDIR. Exception: Write-tool deny-rule tests stay at `~/guardtest`,
  since the rules are `~/**/.env` and don't cover $TMPDIR.
- Fix issues one at a time, riskiest first.

## Config log
- A dated, numbered log of config steps lives at the path in `local.md`, with
  an archive for older steps and a "Current state" section kept up to date. Add steps only for
  changes or reviews of settings, memory, CLAUDE.md, git config or tooling; don't log edits to,
  or reviews of, the log itself.
- The log is state: edit the live file (the private repo keeps a snapshot).
- Other sessions log too: re-read the log just before drafting a step, number it highest
  existing + 1, and append it after the last step.

## After a Claude Code update
Run when the user asks, or suggest it when `claude --version` differs from the "Last verified"
line in the log. Claude runs each check; the user answers prompts. Expected results in
brackets. Checks 3 and 4 are the only allowed `git push` / `gh` runs (global CLAUDE.md ›
Sandbox). Folder names for checks 9 and 10 are in `local.md`.
1. **Sandbox on:** `echo $TMPDIR` [set to /tmp/claude-…].
2. **Config protection:** `stat -c %F ~/code/.claude/settings.local.json` and
   `[ -w ~/code/.claude/settings.local.json ]` [read-only regular file; a device if missing]
   and `[ -w ~/.claude/settings.json ]` [read-only].
3. **Bare ask rules match:** in a new empty repo under `$TMPDIR` (no remote), `git push`
   [prompts; user answers No with "continue"].
4. **gh stays sandboxed:** `gh auth status` [the `gh` ask rule prompts: answer Yes. In auto
   mode the sandbox then blocks api.github.com without asking ("not in this command's
   allowed_domains"); in other modes a network prompt follows: answer **No**. Either way it
   fails with a blocked api.github.com and gh calls the token invalid. A Yes to a network
   prompt allows the host for that session (expect `HTTP 401: Bad credentials`). A valid
   login means it ran outside the sandbox].
5. **mmdc rule:** `echo mmdc-ask-rule-test` [prompts].
6. **Deny rule:** Write tool on `~/guardtest/.env` with `FAKE=1` [refused by the deny rule; if
   it's created, delete it and stop]. Keep it under `~`: the rule is `~/**/.env`, so a
   `$TMPDIR` path isn't covered.
7. **Plugins:** `/plugin` in a session started in `~/code` [enabled: exactly the plugins set
   true in user `enabledPlugins` plus `~/code/.claude/settings.local.json`, and plugins
   synced from claude.ai; built-in MCP servers are expected].
8. **denyWrite:** `[ -w ~/.config/gh ]` and `[ -w ~/.config/git ]` [both read-only].
9. **Nested repo guards:** in a session started in a folder that holds repos (not a repo
   itself), `test -w` on one repo's `.git/hooks`, `.git/config` and `.claude` [all refused; a
   README in it writable as a control]. The git block is Claude Code's undocumented built-in;
   if it stops, only sessions started in `~/code` keep the git guards.
10. **`.env` reads refused:** (a) Read tool on `~/guardtest/.env`, which doesn't exist
    [refused, "denied by your permission settings"; "does not exist" means the deny rule
    stopped matching]. (b) In a repo that has a real `.env`:
    `find <repo> -maxdepth 1 -name '.e*' -printf '%s bytes, type %y\n'` [`0 bytes, type c`:
    the sandbox masks the real file. A real size with type `f` means sandboxed commands can
    read it, so stop and don't open it]. Neither part shows file contents; never test this
    by reading a real `.env`.
Record the result as `Last verified: <version>, <date>` in the log. If a check fails, log it as
a new step before changing anything.
