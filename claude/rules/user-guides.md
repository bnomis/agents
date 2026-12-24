# User guides

User guides exist to help someone install, configure, and run the
software, and to understand the trade-offs well enough to make informed
choices. They are not architecture docs or contributor docs.

## Location

User guides live in the project's `docs/` directory, one file per command
or script, named after it (`docs/<command>.md`), and listed in
`docs/index.md`. `README.md` links to `docs/index.md`, and gives each
command one line pointing at its guide rather than repeating it. Update
the existing guide rather than creating a second one for the same command.

## Every user-facing command or script gets a guide

A command or script a person runs - a CLI, a `bin/` script, its wrapper -
is not done until its guide exists in `docs/`. Write the guide in the same
change that creates the command: how to run it (the environment it needs
and the command line), every option with its default, what it writes and
where, and what to do when it fails. A task list that adds such a command
names the guide as a subtask of the same task.

## What to include

- **Install**: prerequisites, install command, verification step.
- **Configure**: every config option, with defaults and trade-offs.
- **Run**: minimal "hello world" command, then common workflows.
- **Examples**: runnable and copy-pasteable. If a placeholder is
  needed (`<api-key>`), say where the value comes from.
- **Why**: what problem the software solves; key behavioural choices
  and their trade-offs, so users can decide whether the defaults fit.
- **References**: link to stable sources (official docs, RFCs) over
  blog posts. Use relative links for in-repo references.

Lead with a working example before exhaustive options.

## What to leave out

- Internal architecture, contributor workflow, API internals - those
  belong in `CONTRIBUTING.md` or architecture docs.
- Change history - that belongs in commit messages, PR descriptions,
  or `CHANGELOG.md`.

## Keep guides in sync with code

When a change affects user-visible behaviour (config keys, CLI flags,
defaults, output format, install steps), update the user guide in the
same commit. A PR that ships behaviour changes without doc updates
isn't ready to merge.

The same holds when the change came from elsewhere (an upstream library
now writes a different value) and the work at hand fixes only its other
effects. When fixing a stale value, search the docs for every copy of it
and update each one in the same change. A stale example you have found
is fixed, not reported as "left unchanged": a report that names it
without fixing it leaves the user to ask why.

Rewriting the section about the changed interface is not enough: other
passages describe the old behaviour too - a prerequisite, a "how it is
served" note, a timing, a sibling spec's background. Before the change is
done, search every user doc and spec in the repository for the old
behaviour's words (the removed option, the old command form, the component
that no longer does the job), not only its name, and update each hit or
say why it stays (a dated record). A task list's documentation task names
that search as a subtask, so it is run, not remembered.
