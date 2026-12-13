---
name: code-references
description: Official docs and linters for Bash, Python, JavaScript/Node.js, GNU coreutils, sed, grep, diffutils, gawk, findutils, git and jq. Use before writing or running code in these languages, including one-line commands and scratchpad scripts, and when checking how a command or option behaves.
---

# Code references

Read the page for the topic, not memory.

- Bash: https://www.gnu.org/software/bash/manual/bash.html; ShellCheck (installed), one page
  per finding at https://www.shellcheck.net/wiki/ (e.g. `/wiki/SC2016`); style: Google Shell
  Style Guide, https://google.github.io/styleguide/shellguide.html; common bugs: BashPitfalls
  (Greg's Wiki), https://mywiki.wooledge.org/BashPitfalls
- Python: https://docs.python.org/3/ (read the page for the topic, e.g. a module's docs, and
  its version notes); security: Security Considerations,
  https://docs.python.org/3/library/security_warnings.html; style: PEP 8,
  https://peps.python.org/pep-0008/; packaging (projects,
  `pyproject.toml`, dependencies, virtual environments): Python Packaging User Guide,
  https://packaging.python.org/; Ruff (installed), https://docs.astral.sh/ruff/
- JavaScript: MDN Reference, https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference;
  Node.js API docs for the installed major (`node --version`),
  https://nodejs.org/docs/latest-v<major>.x/api/, and its security best practices,
  https://nodejs.org/learn/getting-started/security-best-practices; npm,
  https://docs.npmjs.com/; ESLint (installed in `~/.local/share/eslint-tools`, with its config;
  run `~/.local/share/eslint-tools/node_modules/.bin/eslint -c
  ~/.local/share/eslint-tools/eslint.config.mjs <file>` from the file's own folder: files
  outside the working folder are skipped with only a warning), https://eslint.org/docs/latest/.
  OWASP: the JavaScript and TypeScript Security, Nodejs Security and NPM Security cheat sheets.
- GNU coreutils, https://www.gnu.org/software/coreutils/manual/coreutils.html; sed,
  https://www.gnu.org/software/sed/manual/sed.html; grep,
  https://www.gnu.org/software/grep/manual/grep.html; diffutils,
  https://www.gnu.org/software/diffutils/manual/diffutils.html; gawk,
  https://www.gnu.org/software/gawk/manual/gawk.html; findutils,
  https://www.gnu.org/software/findutils/manual/find.html (Claude's Bash runs `find` as
  Claude Code's built-in bfs: test scripts with `/usr/bin/find`); git, https://git-scm.com/docs,
  and the Pro Git book (workflows, commit messages), https://git-scm.com/book/en/v2;
  jq, https://jqlang.org/manual/
