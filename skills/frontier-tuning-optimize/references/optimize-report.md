# Optimize report

The Optimize report is one HTML file that gives the person a lasting account
of what was tried and learned. [Report saving](../../shared/report-saving.md)
owns the folder, name, git check, opt-out and write.

## When to write

Write one whenever the person asks, including before a keep or restore
decision. A round still waiting for that decision shows as "awaiting your
decision", with its paired result. The decision rests on the comparison in
chat, not on the report. After a keep or restore decision, offer one with the
next-step recommendation that
[keep, restore or review](optimization.md#keep-restore-or-review) gives. When
an earlier report showed that round as "awaiting your decision", offer an
updated one. Skip the offer when reports are off, as report saving says.

After writing the report in a turn that called `ask_user`, Optimize's next
question states the saved path, as
[report saving](../../shared/report-saving.md#write-the-file) says. While a
keep or restore decision is pending, that question is the keep, restore or
review choice only when an earlier turn already showed the comparison in
visible chat. Otherwise it offers only **Pause here**, and Optimize shows the
comparison in a chat-only turn before it asks for the decision, as
[keep, restore or review](optimization.md#keep-restore-or-review) says. After a
decision, the question that states the outcome, as
[keep, restore or review](optimization.md#keep-restore-or-review) says, also
states the saved path, and the reply that shows the next step doesn't offer the
report just written again. With no decision pending or just
made, such as after a declined edit, the next question states the saved path
with only **Pause here**.

## Name the file

The name prefix is `optimize-<ALE_ID>-rv<number>-<n>`. `<number>` is the
record's rubric version number and `<n>` is the number of Optimize runs in
that version's `runs`. Take the time from the latest round's first job, such
as `optimize-env_support_02-rv1-2-2026-10-15_14-17.html`. Without a current
record, use `optimize-<ALE_ID>-<n>`, take the rounds from this conversation's
comparisons and list the missing or stale record under Limitations.

## Contents

Write one file under the shared report layout's
[file rules](../../shared/report-layout.md#file-rules) and
[stylesheet](../../shared/report-layout.md#stylesheet).
Escape every CLI string, as its
[escaping](../../shared/report-layout.md#escaping) says.
Show each selected answer exactly, escaped, in a `<pre>`.
Use these parts as `<h2>` headings:

- **Baseline:** the record's baseline job IDs and, when known, the Evaluate
  report it came with.
- **Rounds:** each Optimize run in `runs` order, with the baseline it was
  compared against, plus any change the person declined before it was
  applied. Keep the round labels the conversation used, a
  declined change included, without renumbering. Give the change, its reason
  and the confirmed failure mode it aimed at, its job IDs, the skill version
  or model it measured, the paired result
  as [keep, restore or review](optimization.md#keep-restore-or-review) allows,
  and whether it was kept, restored, declined or is "awaiting your decision".
  When this conversation doesn't show a change or its reason, say it wasn't
  recorded rather than infer it. Show each regressed sample, confirmed failure
  mode or check beside the gain it came with, and an unsettled result as
  inconclusive with what would settle it.
- **Limitations:** each unmet readiness item and limitation, as
  [reading the record](../../shared/evaluate-record-reading.md) requires,
  and any round whose checks can't be confirmed. Also show each of these once:
  - a change the person kept against the agent's advice, with the risk stated
  - a declined return to Evaluate for a grading problem, with its risk
  - a recommended next step the person declined or changed
  - a strategy the person wants kept, shown as a limit

For recorded rounds, list the same job IDs as the record's `runs`. A round
awaiting your decision isn't in `runs` yet, so list the job IDs this
conversation observed for it, and don't write it to the record. Show answers only for the
samples the comparison discusses, never for a
[held-back sample](../../shared/evaluate-record-reading.md), and copy no
other answer, request or personal detail.
