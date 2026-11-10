# Full Evaluate report

The full report is one HTML file with every answer and grading explanation,
written without being asked once every job in the run has results. It does
not wait for a review: a report saved before the review is provisional, says
the review is pending, and is complete in every other part. This file owns
when the report is written; [report format](report-format.md) owns what it
holds and how it looks.

A report needs finished results. If its evaluation state is unknown,
read status once. While it runs, show the Evaluate status line,
say the report waits for results and stop. The person asked for a report, not
progress, so don't pick or write a file, run another command after the status
read or report elapsed time.

## When to write

Report preferences, such as a destination, filename or format, configure a
future report; they do not by themselves request an immediate write. Follow
the [latest-scope rule](../../shared/conversation.md#guide-the-conversation).
For results or review requests with such preferences, check the configured
target under [report saving](../../shared/report-saving.md#pick-the-file).
If it is in Git, explain the blocked automatic save without asking for
permission to write there. A report-only request or an
explicit request to save now follows the named-target rules below.

In the results turn, write nothing: earlier same-turn writes lost chat content
or rows. Send that reply as [review](results-review.md#results-turn) describes.
Unless reports are off, before the reply's last lines, pick the file, because
the announcement needs its full path. Pick it as
[report saving](../../shared/report-saving.md#pick-the-file) describes, with the
name prefix `baseline`.

- No git root: say "When you reply, I'll save the full report, with the real
  answers, at `<full path>`. Say "don't save reports" to skip it for this
  session."
- A git root: say the report won't be saved there, and offer to save it when
  asked.

In the person's next turn, save the announced report first, whatever they
ask, then continue with their request: a review, a complete answer, more
detail, the next step or anything else. During an
[independent review](results-review.md#independent-review), save it after its
review questions instead. Skip this when the reply declines the
report or reports, or names another place for it; a named place follows the
named-target rules below. A request to inspect one example still continues
with [inspect one example](inspect-example.md) after the save, including its
tool-effect checks and cost confirmation. An explicit request that does not
name a path uses the announced file.

Before the write,
recheck the announced file as
[report saving](../../shared/report-saving.md#write-the-file) describes. With
no git root, create it, or the next free name. With a git root, write nothing.
This write keeps the completed results and assembled report evidence from the
results turn. During an independent review, finish its review questions first and load
the evidence its questions need, including `rubrics list --skill-id`. Once the
report is due, run only the target recheck before the save-or-skip decision.
Do not call list, help, executions, status, results or diagnostics again, and
open no guidance other than [report saving](../../shared/report-saving.md),
and [report format](report-format.md) only if this conversation has not read it,
and likewise its [report layout](../../shared/report-layout.md), before that
decision. Once the report is saved or safely skipped, resume the
person's request through normal routing, including any guidance it needs and
an `ask_user` question in the same turn. The first question after the write
carries the saved path, as [Next step](review-checkpoint.md#next-step) describes.
When the turn asks nothing, say the saved path, or the skip and its reason,
in chat.

When they ask only for the report, only name a `.html` file or a folder for it,
or ask to save it now, write it in that turn as
[report saving](../../shared/report-saving.md#write-to-a-named-target) says.
After **Write it there**, write the file, then ask one question that offers only **Pause here**
and states the saved path; do not end the turn after that write.

A saved report is never replaced. When a later review adds labels or changes
notes, the record holds the labels and
[Next step](review-checkpoint.md#next-step) shows changed notes. When the person
asks for a report that includes the review, write a new file at the next free
name; the earlier report stays.

## Write it

Write the complete HTML once, as [report format](report-format.md) describes,
at the announced path under
[report saving](../../shared/report-saving.md#write-the-file).
For a baseline, then save the [Evaluate record](../../shared/evaluate-record.md#save-the-record).
