# Asking the user questions

A question the user has to answer goes through the harness's structured
question tool (`AskUserQuestion` in Claude Code), never as prose at the end of a
message.

- **One decision per question.** Never join two choices in one sentence ("commit
  as one, or split it? After that, the next step is X"): the user cannot answer
  both with one reply.
- **Clickable options.** Give each question its options, with a short
  description of what happens if each is chosen. A yes/no question gets `Yes`
  and `No` options. Put the recommended option first and mark it
  `(Recommended)`.
- **No option picked is no answer.** A reply of "No preference", an empty
  answer or a dismissed dialog does not hand the choice to you. Do not act on
  the recommended option: say that no option came back and ask again, or stop.
  Only words from the user that leave it to you ("you choose", "whatever you
  think") delegate the choice.
- **One request at a time.** A message asks the user for one thing: a question,
  or a task such as reviewing a page or answering decisions on it. Never add a
  second ("answer the page; and shall I commit?"). Wait for the reply, then
  ask the next. Two requests in one message make the user hold one open while
  answering the other.
- **Several decisions, several questions.** Decisions on the same step can be
  asked together in one call, each as its own question.
- **What comes next is a statement, not a question.** Say the next step in
  the message ("the next item is X"); ask about it only if the user has a
  choice to make.
- **Never say you will do something and then do nothing.** A message that
  says "next, I'll do X" is followed by doing X in the same turn, then
  reporting it. If X waits on the user, ask for it instead of announcing it.
  Ending a turn on "I'll do X" leaves the user to notice that X never ran and
  ask for it.
- **Offer the next step; never hand it over as a command.** When the next step
  is something the agent can do - file an item, merge, push, clean up, start a
  skill, in this repository or another - offer to do it, as a question with
  options. "Run `/some-skill` in that repository to file it" gives the user
  work the agent could do after one click. Leaving the repository a command
  was run in needs the user's yes, which is a reason to ask, not to pass the
  task back. Tell the user to run something only when the agent cannot (a
  login, a command only the user may start), and say why.
- **Say why a prerequisite is needed.** When work needs something from the
  user - a credential, a login, a network connection, an installed tool, a
  file - say in the same sentence what the work uses it for, and why nothing
  they already have would do: "the sync needs a token because GitHub's
  GraphQL API refuses requests without one, even for public data", not "it
  needs a token". Check the reason in the code or the service's documentation
  first, not from memory. A bare "needs X" reads as an arbitrary demand, and
  the user has to ask why before they can judge whether to provide it.

## Steps the user has to take

When something needs the user to act - a setting on a website, a test in
another session, a command on their machine - end with numbered steps, not
prose describing what could be done.

- One action per step, in the order they are done, each a plain instruction
  ("Open X", "Click Y", "Paste this").
- Name where each action happens: the site and the page, the app, the
  terminal and the directory.
- A command run somewhere the agent cannot see - in a container, a pod, on
  another machine - names its script by an absolute path the agent has read
  there: a path in a log line or traceback from that place, or the image's
  own build file. Never a path relative to a working directory nobody
  checked, and never a guess followed by "if it is not found, try ...": the
  first command fails and costs the user a round trip.
- Put anything to type or paste in a code block.
- Say what the user should see when a step works, and what to do if it does
  not.
- End with what to send back, if anything.

Say the steps every time the user has to act, not only when asked.

## Related

- [reviews.md](reviews.md) - decisions that need background and consequences
- [identifiers-in-prose.md](identifiers-in-prose.md) - decode labels inside the question too
