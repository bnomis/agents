# TODO

Open work only, in implementation order, nearest first. Finished items move to
`DONE.md` unchanged. See the shared `todo-add` and `todo-review` skills for
the shape of an item.

## Ruff ignores E501, so the code-layout rule's hard line limit is not enforced here

Found on 2026-12-28 during a `/todo-review`, checking this repository against
`claude/rules/python/code-layout.md` as added in `a142c44` (2026-12-28, "add a
Python code layout rule"). That rule's Line length section says the
formatter's `line-length` is the target and E501, enabled, with
`lint.pycodestyle.max-line-length` set to the hard limit, enforces the limit;
`claude/rules/git-conventions.md` says a rule a tool can check is enforced in
the hooks. Here `pyproject.toml` sets `[tool.ruff] line-length = 160` and
lists `"E501"` in `[tool.ruff.lint] ignore`, with no `pycodestyle` section, so
no line length is checked on commit. Measured on 2026-12-28: `ruff check
--select E501` with a 160 limit passes on `bin`, `claude` and `tests`; `ruff
format --check --line-length 120` would reformat 8 files and leave 41.

Fix direction: drop `"E501"` (and its comment line) from `ignore` in
`pyproject.toml` and add `[tool.ruff.lint.pycodestyle] max-line-length`. The
rule lets a project keep its own values, so keep 160 as both target and limit
unless the operator wants the rule's usual 120/160 pair, which reformats the
files above in a separate `style` commit. Small, no spec.
