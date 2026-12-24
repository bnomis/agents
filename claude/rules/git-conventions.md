# Git conventions

## pre-commit

Install hooks after cloning so linting/formatting runs on each commit:

```shell
pre-commit install
```

If a hook fails, fix the underlying issue. Do not use `--no-verify`.

### A rule a script can check is a hook

A coding rule that only lives in a rules file is broken without anyone
noticing: code written to it from memory drifts, and the drift surfaces
hundreds of hits later, in an audit. So every rule a tool can check is
enforced where the work is committed, not left to whoever writes the code:

- Enable the linter rules that match the project's standards (ruff, mypy
  strict) so they run on every commit.
- Run the project's slower whole-tree checks (an audit sweep, a duplication
  check) as a `pre-push` hook, failing on any unaccepted hit, and run the
  same command in CI so a push that skipped the hook is still caught.
- A check that needs a private repository in CI gets a read-only credential
  (a deploy key held as a secret), not a skipped job.
- When a project adopts a rule, add its check to the hooks in the same
  change; a rule with no check is a finding in the next audit.

Install both hook types after cloning: `pre-commit install --hook-type
pre-commit --hook-type pre-push`.

## Branching

Use feature branches (`feat/short-description`) unless told to use worktrees.
Rebase onto main before opening a PR.

Create the branch before the first edit, not at commit time, in every
repository the work touches: a sibling repository changed in passing (a
config, a chart, a script) gets its own branch too. Check with
`git status -sb` before editing; if it shows the default or a release
branch, run `git switch -c <branch>` first.

Check again in the same command as every commit and push, not only before
the first edit: between turns the user may merge the PR, switch the checkout
to the default branch and pull, and a bare `git commit` then `git push` lands
the next change on that branch unreviewed. Make the commit command fail on a
default or release branch:

```shell
case "$(git branch --show-current)" in main|master|release-*) echo "on $(git branch --show-current): stop"; exit 1;; esac
```

Before adding to an existing PR's branch, check the PR is still open
(`gh pr view <n> --json state`); a merged PR's follow-up gets a new branch.

## Commits

### Format

```text
<type>(<scope>)?: <description>

[optional body]

[optional footer(s)]
```

Scope is optional. Use `!` after the type (or a `BREAKING CHANGE:` footer)
for breaking changes: `feat(api)!: drop /v1 endpoints`.

### Types

- `feat` - new feature
- `fix` - bug fix
- `docs` - documentation only
- `refactor` - neither fixes a bug nor adds a feature
- `perf` - performance improvement
- `test` - adding or correcting tests
- `build` - build system or dependencies
- `ci` - CI/CD changes
- `chore` - tooling that doesn't fit above
- `revert` - reverts a prior commit

### Subject line

- 50 characters or fewer (including the `type(scope):` prefix).
- Lowercase first word, no trailing period.
- Imperative mood: "If applied, this commit will __."
- Be specific. Avoid "fix bug", "update code", "this commit...".

Good:

```text
add user authentication
fix null pointer in cart service
remove deprecated API endpoint
```

Bad:

```text
added user authentication          # past tense
fix bug                            # vague
user authentication added          # descriptive, not imperative
```

### Body

Use when the change isn't self-evident from the diff: non-obvious
rationale, breaking changes, issue references. Wrap at 72 characters.
Explain *why*, not *what*.

A consequence someone must act on later (refit, migrate, re-run, a missing
guard) does not live only in a commit body, which is read once. If the code
does not already guard it, file it in the project's `TODO.md` (`/todo-add`)
before committing, and ask whether the same hazard applies beyond this
change.

### Granularity

One logical change per commit. Don't bundle refactors with feature work.
Avoid `WIP` commits on branches that will be reviewed.

## Data files stay out of git

Never commit generated data: result JSON, model outputs, samples, datasets.
They live in a data directory outside the repository; only small
human-readable records made from them (a report, a review) are committed.

- A spec or task list that writes output names where it goes. Point that
  output outside the repository, and ignore the data's extension in the
  directory where its records live, so a slip fails at `git add`.
- Before a commit, `git diff --cached --stat` and check any file over 1 MB:
  if it is data, move it out. Git hosts refuse files over their size limit
  at push, after the file is already in history, and removing it then means
  rewriting every unpushed commit that holds it.

## The user's own changes

Leave uncommitted changes you did not make out of your commits. Mention one
once, when you first notice it, and never again: not in status summaries,
commit reports or "next step" messages. The user knows about their own working
tree, and repeating it is noise.

A change the user made by following this session's own instructions - a
submodule pointer moved, a file regenerated, a step from a guide the session
wrote - is part of the work, not their own unrelated change. Ask once whether
to include it in the commit or push being made, rather than leaving it out
without a word.

A commit is not free for the files it leaves out. pre-commit stashes every
unstaged change, checks out the index's version of each file, and writes the
changes back afterwards, so every unstaged file is rewritten. Where the agent's
git sees changes the user's does not (line endings under a different
`core.autocrlf`, a checkout shared between two machines), the rewrite and the
index the agent's git writes make the user's git rehash those files and show
them as modified. Before committing in such a checkout, run `git status` with
the user's settings, as far as they can be known; if it shows files the user's
git does not, ask before committing there rather than after.
