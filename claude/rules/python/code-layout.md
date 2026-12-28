---
paths:
  - "**/*.py"
---

# Code layout

Code is read far more often than it is written, by people who did not write
it. Dense code - long lines, functions with no breaks, few comments - makes
the reader rebuild the author's reasoning from the statements alone. Lay code
out so its structure and intent can be seen at a glance.

## Line length

- Aim for a target width, and allow lines past it only up to a hard limit,
  where wrapping would hurt more than it helps: a long string, a URL, a
  message that reads better whole.
- In ruff, the formatter's `line-length` is the target, and E501 (line too
  long), enabled, with `lint.pycodestyle.max-line-length` set to the hard
  limit, enforces the limit:

  ```toml
  [tool.ruff]
  line-length = 120

  [tool.ruff.lint.pycodestyle]
  max-line-length = 160
  ```

- Use the project's own values where it sets them; the example above is the
  usual pair.

## Blank lines

- Split a function into steps: each group of statements that does one thing
  (read the input, check it, compute, write) is followed by a blank line.
- A function of three or four statements that do one thing needs no break.

## Comments

- Give each step that is not obvious a comment above it, saying what the step
  does and why, in a sentence: the reason for a check, the case a branch
  handles, where a number comes from. Do not restate the code
  (`# increment i`).
- Put every comment on its own line, above the code it describes, never at
  the end of a line. That holds for constants and dataclass fields too:

  ```python
  # Requests sent at once: enough to keep the service busy, few enough to stay
  # under its rate limit.
  DEFAULT_WORKERS = 8
  ```

  not

  ```python
  DEFAULT_WORKERS = 8  # requests in flight at once
  ```

- Tool pragmas that only work on the line they apply to (`# noqa`,
  `# type: ignore`, `# pragma: no cover`) are not comments and stay at the
  end of that line. Give the reason above the line when it is not obvious.
- Docstrings still describe the function's contract (what it returns, what it
  raises); comments describe how the body gets there.

## Related

- [argparse.md](argparse.md) - one argument per line in argparse calls
