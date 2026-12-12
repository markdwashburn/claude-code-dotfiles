# Design notes

Why the config is built the way it is. Each point came out of something that went wrong or
cost more than it should have.

## Safety

- **The sandbox is the boundary; ask rules are a net.** Sandboxed commands can't write outside
  the session's folders or reach unlisted hosts, so the ask list only covers common
  work-losing commands (`git reset`, `git clean`, `rm`, …) rather than trying to list every
  risky one. Any command allowed outside the sandbox can run arbitrary programs through git
  options, aliases or hooks, so each one must also match an ask rule, and the list stays
  minimal.
- **No auto-allow for sandboxed Bash, no allow rules for anything that writes or sends.**
  Approval stays a human decision for anything outward-facing or hard to undo.
- **Claude can't edit its own config.** Settings, CLAUDE.md files, rules, skills and tools are
  write-protected from the sandbox. That's why the live files are copies installed by chezmoi
  and not symlinks into this repo: a symlink would make the live file writable through the
  repo path and undo the protection.
- **Path guards, checked at every session start.** A repo's `.git/hooks` or `.git/config` runs
  code on the next git command, and its `.claude` folder changes the next session's settings.
  All three are write-protected for every repo. One list in the data file produces all three
  entries, and `check-path-guards` flags drift both ways.
- **Secrets never reach the context.** `.env` files are denied to both the Read tool and the
  sandbox; tests use fake secrets in throwaway folders. The smoke test checks this without
  opening a real `.env`.

## Context and tokens

- **Load instructions where they apply.** Doc links per file type are path-scoped rules: they
  load only when Claude opens a matching file. Rarely used skills can be set to name-only in
  `skillOverrides`.
- **User level beats project level for shared rules and skills.** A session started in a
  subfolder (a repo under `~/code`) loads the CLAUDE.md files above it but not the parent's
  `.claude` folder. Rules and skills meant for all coding sessions therefore live in
  `~/.claude`, with globs that start with `**/` so they match from any start folder.
- **Personal text is split out, not duplicated.** `~/.claude/personal.md` is imported by the
  global CLAUDE.md; `~/code/CLAUDE.local.md` loads beside `~/code/CLAUDE.md`. Neither needs an
  approval dialog, and nothing loads twice.
- **Memory is state, not a journal.** Each memory holds the current state with an "as of"
  date and the command that re-checks it, stays around 3 KB, and points to git, GitHub or a
  doc instead of copying facts that go stale.

## Working style

- **Existing tools before new code.** Before writing a script, look for the vendor's CLI, an
  MCP server, a skill or a well-known community tool, and write only the missing piece. A
  missing tool is a reason to install one, not to hand-code a replacement.
- **One recommendation, one decision per question.** Claude proposes the simplest route and
  asks each decision on its own, with what changes and why.
- **Official docs over memory.** Read the page for the topic; when docs and observation
  disagree, say so and follow the docs.

## Maintenance

- **Every config change is a diff someone reads.** Edit the repo, review `chezmoi diff`, apply.
- **State is edited live.** Memory and the config log change too often for a diff and an
  apply each time: Claude edits them in place, and the private repo copies them on a cadence
  (at each cleanup review and before a private push).
- **Drift is expected.** Claude Code writes its own settings file; differences are settled at
  each cleanup review instead of being overwritten blindly.
- **A log with a "Current state".** Numbered config steps record what changed and why; older
  steps are archived at each review once their lessons are in the skill.
- **Size budgets.** CLAUDE.md files stay under 150 lines, the memory index around 30 entries,
  each memory around 3 KB.
- **A smoke test after updates.** Ten quick checks confirm the sandbox, deny rules, ask rules
  and guards still behave after a Claude Code release.
