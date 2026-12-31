# Reviews

When the user has to review something - snapshot or output diffs, a spec,
measurement results, generated data, a decision - hand it to them as a review
document, not as commands to run or raw diffs to read in the terminal.

**More than one question for the user is a review, too.** When a turn ends
with two or more questions or decisions for the user - whether to push, commit,
keep a paper, delete a clone - do not list them in the reply. Write them up and
publish them as a review page as below, and give its URL. A single yes-or-no
question may stay in the reply.

## Writing a review document means publishing its page

Writing or updating a review document is what triggers the page, wherever the
document comes from: a skill (specdev, taskdev, an audit), a planning step, or
a one-off. In the same turn, before the message that hands the document over:

1. publish the interactive page (see Make it interactive);
2. put the page's URL in the document's header as `**Review page:** <URL>`;
3. give the URL in the hand-over message, and in the PR description when the
   document travels in a PR.

A hand-over that names a review document without its page URL is incomplete;
check the header line before sending it. A decision asked separately (a
question tool or a decision card) does not replace the page: the choices
beside it still need their approve-or-flag answers.

## The review document

Write it as a file in the repo (for example next to the task list that asks
for the review), so it stays as the record. In this order:

1. **What is being reviewed and how**: one paragraph - what changed, why, and
   what the user does with each item.
2. **Automatic checks**: every check a script can make, run before the user
   sees anything, each shown as pass or fail with the offending items.
3. **The items**: each change with a short commentary on its cause, and what
   it is in plain words, not only its identifier. Changes with no explanation
   go in their own list, marked as needing attention.
4. **Decisions**: each decision needed, with concrete options and a
   recommendation where there is one, explained as below.
5. **Answers**: left empty for the user's verdict, filled in afterwards with
   the date.

Raw diffs are for seeing a change in context, not the way in.

## Explain every decision

A decision must stand on its own for a reader who has not followed the work
that led to it. Give each one:

- **What is being decided**, in one sentence.
- **Background**: the behaviour or history it depends on, in plain words,
  with dates.
- **What it affects**: files, run time, coverage, follow-on work.
- **Each option**: what happens next if it is chosen, not only its label.

A decision that names an option without its consequences cannot be answered
without asking.

- **Find why a setting has its value before recommending a change to it.**
  Search the project's specs, measurements, reviews and `TODO.md` for the
  setting's name, and put the reason it was chosen, with its date, in the
  background. Where a measurement tool and gold data exist, measure; a
  handful of probe examples is not a basis for a recommendation.
- **Search sibling projects before proposing a measurement.** When a setting
  belongs to a shared tool (a worker count, a batch size, a memory limit),
  the projects beside this one that run the same tool have often measured it
  on the same hardware already. Search their configs, specs and records for
  the setting's name before proposing a probe run, and propose one only for
  what none of them has measured.
- **Only call something a decision when the user has something to choose.**
  A choice already made is reported as one ("I chose X because Y; it is
  reversible"), not presented as a decision.
- **Filter the decisions a subagent or spec raises before they reach the
  user.** A point the product already settles (an existing setting, a
  convention every similar feature follows) is described as how the product
  does it, not offered as a choice. A point whose effect is small and whose
  answer follows from what the user has already decided is made and reported.
  Only what is left goes on the page; a page of minor or already-settled
  questions costs the user a comment explaining why each one does not matter.

## Make it interactive

Where possible, also publish the review as an interactive web page (an
Artifact), and read the user's answers back from it. Copy the answers into the
document's Answers section. In the same edit, change the document's
`**Status:**` line to `answered <date>`: a Status line left at "awaiting
answers" tells the next reader that the review is still open.

- **Each decision stands on the page**: its background, what it affects, why
  the recommended option is recommended, and each option's consequence, as
  above - not a link back to the document.
- **Answers are clicks**: approve or flag each item, pick an option for each
  decision, with a comment box beside each.
- **One click accepts the recommendations**: a button at the top picks the
  recommended option for every decision and approves every item, saving
  each answer as if clicked by hand. It fills only what is still
  unanswered, so a flag or a different option already chosen stays, and
  every answer can still be changed afterwards. Make it the page's primary
  action, in its own panel above the first section with a line saying what
  it does; a button tucked into a toolbar and styled like an answer button
  goes unseen.
- **Every item gets a recommendation, even when the spec proposes none.**
  Where a spec or task leaves each item to the user with no default (a
  keep-or-drop list, a set of verdicts), recommend one per item yourself,
  each with its one-line reason, state the rule the recommendations follow,
  and give the page its accept-all button. A page of bare choices makes the
  user decide every item from nothing.
- **Every answer saves as it is made**, to storage Claude can read back (the
  artifact's shared database, not the browser's). No save button and no
  final submit: the user should never have to click save, let alone more
  than once.

Before publishing a review page:

- read this rule from disk again, not from a copy loaded earlier in the
  session: it changes while sessions run, and a page built from an older
  copy misses what was added since;
- check that no button exists only to save: a click on an option writes at
  once, and a comment writes after a pause in typing and when its box loses
  focus;
- check that the accept-all button saves an answer for every unanswered
  item and decision, and leaves answers already given unchanged;
- check that every key the page saves under is a valid document id for the
  store (for the artifact database, letters, digits and `_-.~:@+` only: no
  spaces), and make the stub store refuse an invalid one as the real store
  does; a stub that accepts any key passes a page whose answers never save;
- if its script was copied from another page, copy it by a marker, not by
  line number, run `node --check` on it, and render it once against a stub
  DOM to confirm every item and decision appears.

## Handing it over

- Give the page's URL in the message and open it, and name the same URL in
  the review document's header, so either leads to the other.
- When the user has documents to read or approve - specs, reviews, amended
  specs - list each one with its full absolute path, one per line, amended
  ones included, and publish each as a page in the same turn, giving its
  URL. Do not only offer the page: a path to a Markdown file is not
  something the user can read comfortably, and asking first costs them a
  turn.

## Acting on the answers

An approved item is approval of the change it describes, not an instruction
to run anything. Never start a run - a pipeline, training, extraction, sweep
or any other long or GPU-bound job - unless the user explicitly says to start
it now, even when an approved item is "rerun everything". Make the approved
edits, checks and downloads, then stop: say the run is ready and give the
command that starts it.

## When planning work

A spec or task list with a human review step names the review document's
path and contents, and says that the work stops until every item has an
answer.

## Related

- [markdown.md](markdown.md) - formatting conventions for the document
