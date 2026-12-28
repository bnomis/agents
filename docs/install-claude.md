# `bin/install-claude.sh`

Installs this repository's rules, skills and status line into Claude Code, so
the rules load in every session and each skill becomes a slash command in
every project.

```shell
git clone git@github.com:bnomis/agents.git ~/src/agents
~/src/agents/bin/install-claude.sh --dry-run   # see what would change
~/src/agents/bin/install-claude.sh
```

## Prerequisites

- [`uv`](https://docs.astral.sh/uv/), whose `uvx` runs the installer.
- SSH access to `bnomis/install-in-claude` on GitHub, for the first run of a
  pinned commit: the script fetches the installer from there over SSH. `uvx`
  caches it after that.

## Run

```text
bin/install-claude.sh [--dry-run] [any other install-in-claude option]
```

The script runs the shared installer
[install-in-claude](https://github.com/bnomis/install-in-claude) at the commit
pinned in the script's `INSTALL_IN_CLAUDE_REV`:

```shell
uvx --from "git+ssh://git@github.com/bnomis/install-in-claude.git@$INSTALL_IN_CLAUDE_REV" \
    install-in-claude --source "$REPO/claude" \
    --set-if-absent 'statusLine={"command":"~/.claude/statusline.py","type":"command"}'
```

Its own arguments pass through: `bin/install-claude.sh --dry-run` prints what
would change and changes nothing. See the installer's README for its other
options.

Run it again after adding a top-level entry to `claude/` (a new skill or
rule): an existing entry is a symlink, so edits to it need no reinstall.

Environment: `HOME`.

## What it changes

What the installer does, in short (its README has the detail):

- Checks every option and reads `~/.claude/settings.json` first; a settings
  file that is not a valid JSON object stops it, exit `1`, before anything is
  linked or written.
- For each top-level entry of `claude/` (dotfiles skipped): a file
  (`CLAUDE.md`, `statusline.py`) becomes a symlink in `~/.claude/`; a
  directory (`rules/`, `skills/`) becomes a real directory in `~/.claude/`
  whose entries are symlinks, so `~/.claude/skills/shipit` links to
  `claude/skills/shipit/`. Links are relative. An existing symlink is replaced;
  an existing file is renamed with a `.orig` suffix (numbered when that name
  is taken).
- Prints any dangling symlinks in `~/.claude/` and its immediate
  subdirectories, with a quoted `rm` command to remove them. It does not
  remove them.
- Sets `statusLine` to `{"type": "command", "command": "~/.claude/statusline.py"}`
  in `~/.claude/settings.json`, unless a `statusLine` is already set, in which
  case it is left as it is. Every other key is kept; the first original is
  copied to `settings.json.orig`; the file is written atomically and keeps its
  mode. The status line itself is described in
  [Command line and hooks](reference/cli.md#claudestatuslinepy).

## When it fails

| Exit | Meaning | What to do |
|---|---|---|
| `0` | Installed, or nothing to do | - |
| `1` | `settings.json` is not valid JSON or not a JSON object; nothing changed | Fix or move `~/.claude/settings.json`, then run it again |
| `2` | A bad argument; nothing changed | Check the options against the installer's README |

A failure before the installer starts (`uvx: command not found`, or `git`
refusing the SSH fetch) comes from `uv` or `git`: install `uv`, or check that
`ssh -T git@github.com` authenticates.

## Upgrade the installer

Set `INSTALL_IN_CLAUDE_REV` in `bin/install-claude.sh` to a newer commit
(`git ls-remote git@github.com:bnomis/install-in-claude.git refs/heads/main`,
first field) and run `bin/install-claude.sh --dry-run` to see what it changes.
