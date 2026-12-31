# Check a claim before stating it

A statement to the user about the present - a repository's status, whether a
file exists, what a commit holds, whether a feature is missing, what a change
breaks downstream - comes from a check made for it, not from memory. Each
rule below was broken more than once, and each time the user acted on, or had
to correct, a claim that a command would have disproved in seconds.

## State someone else can change

The user and other sessions work alongside the agent: they commit, push,
merge, edit and delete while a session runs.

- Just before stating the state of a repository, file, branch or running
  process, run the command that shows it (`git status -sb`, `git log`,
  `ls`), and report what it printed.
- Note the time of every such check: run `date -u +%H:%M:%S` in the same
  command. If more than a minute has passed since the last check, check
  again before stating the state, and give the time with the claim: "as of
  14:05 UTC, `main` matches `origin/main`". A state without a time cannot be
  told apart from one remembered from hours earlier.
- Before sending a message, read it once for every sentence that states
  the present state of something - including a closing aside, a "still"
  or a "next step" about a different repository object than the one the
  turn worked on. Each such sentence needs a check run in this turn; delete
  any sentence that has none. An earlier result still in context feels
  known, and that feeling is what lets a stale state through.
- A recap is a statement. The closing report of a ship, merge or queue run
  re-checks every repository it mentions (`git fetch`, then
  `git branch -a --contains <hash>` or `git status -sb`) in the same turn.
- An offer or question is a statement too: "X is still stopped; shall I
  restart it?" claims X's state. Check the process or repository in the same
  turn before offering to act on it, however recently it was last seen.
- A status from earlier in the session, a context summary or another session
  is a lead, not a fact. Check it in the repository that actually holds the
  file (`git rev-parse --show-toplevel`); if it cannot be checked, say when it
  was observed, and never base a design choice on it.
- That includes your own pending work. "X is still uncommitted" or "X waits
  for Y" about something you left open turns ago claims the present state of
  both X and Y; the user may have done X or fixed Y since. Check both before
  saying either, in the same turn.
- A queue or agent log records what was tried, not what was committed.
  Confirm a defect seen in a log in the committed state (`git show <commit>`
  or the file) before reporting it.

## Absence

- Before saying a capability does not exist, search by the likely function
  name, not a substring (`link_latest`, not `latest`), and search the
  project's sibling libraries as well as the project itself.
- Unless the search was exhaustive, say "I did not find X" and how you
  looked, not "X does not exist".

## Whether data is still usable

"Do these files need remaking?" or "is this ready to run?" asks whether the
thing that reads the data will accept it, not whether the thing that made it
would make it the same way again.

- Check from the consumer's side, at the version that will run: load the file
  with the reading tool's own loader, or run the real pipeline on a few real
  records. A producer that reproduces its old output byte for byte proves
  only that the producer is unchanged; the reader may have moved on.
- Before handing over a long run as ready, run every stage it will run on a
  small real sample, not only the configs through their validators and the
  scripts through their usage checks. A format or permission fault then shows
  in minutes, not at the start of the operator's run.
- "Already installed", "already cached", "already downloaded" - of a model,
  an index, a dataset or a tool - is a claim about what the consumer can
  load, so it comes from loading it the way the consumer will, offline,
  before it goes into a spec or a hand-over. A folder, a snapshot or a
  package directory that exists proves nothing: another project may have
  fetched only the part it needs (a model's tokenizer without its weights).
- When only part was checked, say which part ("the separator reproduces the
  files; I have not loaded them with the current tools") rather than a
  bare yes or no.

## Impact on another project

A command the user runs in one repository (a review, a ship, a clean-up)
stays in that repository: the checks below apply only where the user has
asked about the other project, never as a reason to widen a command's scope.

- When a finding's impact depends on a consumer in a sibling project, read
  the consumer's code and, where cheap, run it on the case in question before
  describing the impact.
- Never present "could matter, unchecked" as a conclusion: check it, or say
  it is the next step and do it.
- Never write "I haven't checked" about something a command could settle. A
  report that names a follow-up in another repository runs the check first (is
  it filed there, is it done, does the code still behave so) and states what it
  found, with the time. This read is not a widening of the command's scope;
  changing that repository would be. What is not worth checking is left out.
- That holds for a finding a subagent reports outside its brief: check it
  before relaying it, then file it or drop it. Passing it on marked "not
  checked" leaves the check to the user.
- Before filing a gap in another project, find out how that project is
  actually used. A file for local development (a compose file, a dev
  script) is not its deployment, and a one-line remark in another
  project's document is a lead, not evidence. If the repository does not
  say how it is used, ask before filing; never file the gap with a
  "suspected" cause instead.

## Related

- [reviews.md](reviews.md) - how findings reach the user
