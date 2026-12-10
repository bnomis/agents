# TODO

Open work only, in implementation order, nearest first. Finished items move to
`DONE.md` unchanged. See the shared `todo-add` and `todo-review` skills for
the shape of an item.

## The test-log scan reports a multi-session log by its last session's counts

Found on 2026-12-10 while reviewing one project's test logs. A make target
there runs a CPU pytest session, then a GPU session, into one log file. The
first session ended "2 failed, 455 passed, 3 skipped, 245 deselected" and the
second "9 passed"; `scan.py` gave the log's summary as "9 passed" and its
counts as 9 passed, 0 failed. The log was still marked INVESTIGATE, but only
because the first session's short test summary printed its two `FAILED`
lines.

Cause: `read_log` in `claude/skills/test-log-review/scan.py` keeps only the
last line that matches `SUMMARY` (`summary = m.group('body')` overwrites it on
each match) and builds `counts` from that line alone.
`LogReport.needs_investigation` checks those counts and the `FAILED`/`ERROR`
lines, so an earlier session's failures are flagged only if that session
printed a short test summary; one run with `-rN` would show as clean.
`test_scan.py` has no log with more than one session.

Fix direction: read every session's summary line, sum the counts across
sessions, list each session's summary in the text and JSON output, and mark
the log INVESTIGATE when any session has failures or errors. Add a
`test_scan.py` case with a two-session log whose first session fails without
`FAILED` lines and whose last passes. Small, no spec.
