# Command line and hooks

Reference for the status line and the hooks this repository runs. The
auditme checker, the `no-project-names` check, their hooks and the Stop hook
are documented in the auditor repository (`bnomis/auditor`, <https://bnomis.github.io/auditor/reference/cli/>).

## `bin/install-claude.sh`

The installer has its own guide: [`bin/install-claude.sh`](../install-claude.md).

## `claude/statusline.py`

```text
statusline.py < status.json
```

A Claude Code status line command. Reads the session's status JSON on stdin
and prints one line of the available parts joined by ` | `:

| Part | Source |
|---|---|
| Model name | `model.display_name` |
| `ctx: N%` | `context_window.used_percentage` |
| `5h: N%` | `rate_limits.five_hour.used_percentage` |
| `cwd: <dir>` | `workspace.current_dir` |
| `git: <branch>+S~M` | `git` in the working directory: `S` files staged (green), `M` modified (yellow); omitted outside a repository |

A missing, zero or wrongly typed field is left out. When stdin is empty or
not a JSON object it prints an empty line. It writes nothing else and always
exits `0`. Environment: none.

The installer links it to `~/.claude/statusline.py` and sets it as the status
line, unless one is already set.

## Pre-commit hooks

This repository publishes no hooks. Its `.pre-commit-config.yaml` pins
`auditme-changed`, `auditme-all` (at `[manual, pre-push]`) and
`no-project-names` from the auditor repository (`bnomis/auditor`,
<https://bnomis.github.io/auditor/reference/cli/>), which documents each
one. It also runs `ruff-check`, `ruff-format` and `shellcheck` from their own
repositories.
