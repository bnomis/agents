# TODO

Open work only, in implementation order, nearest first. Finished items move to
`DONE.md` unchanged. See the shared `todo-add` and `todo-review` skills for
the shape of an item.

## The installer's guide is not at `docs/install-claude.md`, and `README.md` does not link `docs/index.md`

Found on 2026-12-28 during a `/todo-review`, checking this repository against
`claude/rules/user-guides.md` as changed in `643efc6` (2026-12-24, "put every
command's guide in docs/"). That rule's Location section now says each
command's guide lives in `docs/<command>.md`, listed in `docs/index.md`, and
that `README.md` links to `docs/index.md` with one line per command pointing
at its guide.

Here the guide for `bin/install-claude.sh` is a section of
`docs/reference/cli.md` ("Command line and hooks"), shared with
`claude/statusline.py` and the pre-commit hooks; `docs/index.md` and the
`mkdocs.yml` nav reach it only as `reference/cli.md`. `README.md` describes
the installer in prose and has no link to `docs/index.md`.

Fix direction: move the `bin/install-claude.sh` section to
`docs/install-claude.md`, list it in `docs/index.md` and the `mkdocs.yml`
nav, and leave `docs/reference/cli.md` holding the status line and hooks with
a pointer to the new page; update the links to `reference/cli.md` in
`docs/index.md` that mean the installer. Give `README.md` a link to
`docs/index.md` and one line for the installer pointing at its guide. Decide
in passing whether `claude/statusline.py` counts as a command a person runs
(Claude Code runs it, not the user); if it does, it gets
`docs/statusline.md` too. Small, no spec.
