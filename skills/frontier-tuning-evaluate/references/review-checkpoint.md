# Review the answers and choose the next step

Use this with the [results review](results-review.md), which owns the results
turn, the results table, usage, noise and failure groups. This file owns the
person's optional review of the answers, the review labels, the recommendation
and the Evaluate checkpoint.

## Review questions

Ask review questions when the person chooses a review, one at a time with
`ask_user`, using the Evaluate choices in
[Questions](../../shared/conversation.md#questions) exactly. A named example
and a stated reason are not a verdict. They can stop or skip it at any time.

When the person says outside a review that a grade is too high or too low,
offer that example's review questions, even when they only asked to remember
it. A chat remark is not one of the choices, and for an example already
labeled it reopens its questions. Before the first question, as
[proposal review](../../shared/conversation.md#review-a-proposal) places
context, say in one sentence that skipping keeps the dispute only as a
limitation beside gains, while a label lets tuning act on it first when the
check passed an answer they reject. End by asking which example they mean or,
when one is named or under discussion, whether to review it now. When that
example ran in more than one repeat, review the repeat whose grade they
dispute, and when that isn't clear, ask which repeat in that same closing
question.

A dispute can reverse a failure mode the person confirmed, in this
conversation or with `status` `confirmed` in the record's `failureModes`. That
happens when the grade they call too low marks the answer down for that
failure. Then add one reversal sentence that names the failure mode, says they
confirmed it and names any tuning change built on it. In a review, make it the
last line of the fairness question or, when none follows, one of the next
question's closing lines. Outside a review, put it beside the skipping
sentence above. They still decide the dispute.

A verdict they give keeps its label, even if they stop after it. When they
name no example, skip or stop before a verdict, or choose Pause here after an
unrevised "I'm not sure", record a `limitations` entry naming the job, any
sample and the direction, such as "grade disputed as too high, not reviewed".
When the job is already saved, write the limitation to the record that holds
it with the [file-edit rules](../../shared/evaluate-record.md#save-the-record),
then say "Limitation recorded in `<full path>`." where that file places
record-write sentences; otherwise it goes in with the next record save. When
that save was skipped or failed, such as with reports off or a git skip, say
it lasts only for this conversation.

Make the recorded answer available before asking. Lay out the verdict
question so the person reads the judgment first and can tell the answer apart
from the evidence around it:

1. "Does this answer handle the request correctly?" on the first line, with
   nothing before it.
2. One short ID line with the evaluation job ID and the sample ID, plus the
   model or repeat when examples differ in them.
3. Labeled parts, each bold label on its own line, leaving out a part the
   example doesn't have:
   - **Request**, the request as recorded.
   - **Source**, material the request itself supplies, such as a pasted
     email. Passages a tool returned stay under **Tool evidence**.
   - **Answer**, the complete recorded answer.
   - **Tool evidence**, the returned tool messages. Show
     [identity tools](../../shared/directory-data.md) only by tool name and
     call count.
   - **Check**, the check's name and criteria from `rubrics list --skill-id`,
     tied to the grade as
     [check identity](../../shared/evidence.md#check-identity) says.
4. Last, in short lines: any save or record sentence another owner puts in
   this question or a reversal sentence, then progress such as "Example 2 of 5".

When the question fits, ask it with `ask_user` with no chat-only turn first.
A summary or an excerpt is not the
answer. Never cut criteria to fit. When no answer was recorded, say so; a [fresh run](inspect-example.md) is a separate
paid choice, never started to fill the gap.

When a verdict or agreement question would pass about 1,800 characters, a
readability budget rather than a measured host limit, move its parts out of
it. For an agreement question the parts are **Grade** and **Grader
reasoning**; its verdict is in, so that example's grade is no longer held. If
the current turn already asked a question, such as the previous example's
agreement question, end it after that answer, asking nothing more, and show
the parts on the person's next reply. Show the ID line and the parts in chat
in a turn that asks nothing, with no grade still held for the review, and say
the question follows their reply. On the reply after the parts, ask the
question with its first two lines, where the parts are and its last lines.
Continue this way only while the review is still wanted: when either reply
stops or skips the review, asks for the grades or changes the request, follow
that instead of showing the parts or asking. A saved report's section can
stand in for the chat turn only when the report shows no grade still held for
the review; the question then names the report's full path and that example's
section.

Ask each question separately, one example at a time: its verdict, then its
agreement question and any fairness question, then the next example's verdict. An independent review
keeps this order. Skip a verdict or agreement question only when
the person already used one of its choices, or chose Pause here after an
unsure answer. The host hides chat in a turn that asks, so the agreement
question puts "Does this grade agree with your verdict?" on its first line,
with nothing before it, and the same ID line next, then **Grade**, written as
the table's Score rule says, **Grader reasoning**, as returned, and the same
last lines, unless the length rule above moved them out. Ask the fairness question only after "The
grade is too high" or "The grade is too low", and never when grader reasoning
is missing or empty. After "I'm not
sure", explain the example and its check in the next question and offer
Pause here, even when asked to stop. Pause here then ends the review, not
the turn: unless the unsaved-report notes in [Next step](#next-step) apply, ask
the outcome question, as Next step says. An
unrevised "I'm not sure" is not reviewed. When the person asks what the agent did on an example, follow
[inspect one example](inspect-example.md).

Record the person's verdict, not sensitive answers. Each label has `job`, `sample`,
`verdict`, `reason`, `grade`, `agreement`, `lenient`, `resolved` and
`agentView`, keyed by the evaluation job ID and the sample ID. The verdict and
agreement are the person's; `grade` is the grader's; `agentView` is yours,
recorded after the verdict, beside it, never in the verdict question. When the
grade was seen first, write "given after seeing the grade" in `reason`. Count a review only after a verdict
other than an unrevised "I'm not sure", in digits, such as `2 reviewed`.

A lenient disagreement is a passing grade on an answer the person rejected.
Agreement does not clear it. It is the first risk to explain before tuning.

When every grade gets a quick agreement, ask what an expert would have done
better on the best run, or say why that ask is skipped: a quick review misses leniency.
A skipped review leaves examples not reviewed, resolves no disagreement and
approves nothing.

## Next step

[Readiness](readiness.md) owns the checkpoint's ready or not-ready
recommendation, where each choice leads and how the choice is recorded.

Review the actual failures first. Unclear evidence never silently adds runs.

| Observed problem | Failure group | Recommend |
| --- | --- | --- |
| A tool or required source failed | Tool or source failure | Correct that setup before treating it as an instruction or model failure |
| The check judged an answer unfairly | Check may be unfair | Correct the check with [Rubric tuning](rubric-tuning.md) and establish a new baseline |
| Examples miss the task | | Revise the examples in Setup and establish a new baseline |
| A clear missing instruction caused the error | Answer wrong | Show a concrete instruction edit; provider Skill refinement is a separate paid option when broader refinement is useful |
| Answers need a different execution strategy | | One explained, bounded [inference comparison](../../frontier-tuning-optimize/references/inference.md#use-a-probe-to-inform-the-training-decision) |
| A recurring gap remains and suitable training data and model support exist | | A model fine-tuning experiment with explicit training scope and follow-up comparison |
| Answers meet the agreed goal | None, every example passed | Finish: keep the current configuration or offer Deploy |
| A sample unscored in every repeat is itself at fault | Not graded | Fix or replace that sample through Improve the evaluation, as [read results](read-results.md#unscored-runs) routes it, then take a new baseline |
| Evidence is unclear | Not graded | Explain what is missing; inspect it or propose one scoped way to learn more |

When examples fail, recommend for the group that the
[failure groups](results-review.md#failure-groups) select. Say what failed, why it matters,
the change or investigation it calls for and how its effect would be checked.
Use the actual severity and uncertainty instead of applying unreviewed universal
failure percentages or token-ratio thresholds. The
recommendation starts no paid work or run, changes no resource and moves to no stage.

Ask the Evaluate checkpoint with `ask_user` when the person moves on. Offer **Improve the evaluation**, **Plan tuning**,
**Finish** and **Pause here**, all four, including after a failed write or a
git skip. The host hides chat in that turn, so put the failure groups and one
recommendation in the question.

Keep the question under about 1,800 characters, a line or two per part, the rest in the report: the save sentences and reviewed count below,
open disagreements, the recommendation with readiness, the failure groups
by count, and each failure mode with one or two representative runs, each cited
by its full sample ID, with the job ID named once when they share one. The complete per-run [notes](failure-modes.md#notes) go in the report.

When no saved report holds this review's notes, nothing shows them. That
happens when reports are off, after a git skip or a failed write, or when a
review answer changes the notes of a report saved before this review, such as
by moving an example to another group. The host
hides chat in every turn that asks a question, the review's included, so notes
written there are never seen. A report still to be written is not one of these.
It saves after the review answers and holds their notes. This never
replaces the verdict questions. So end the review turn after its answers and
any record labels, asking nothing more and leaving the notes for the next
reply. On the next reply, whatever it says, show the complete
notes, for every failing run, in chat and ask nothing, with the
reason the report lacks them, and say the next-step question follows. Leave
a saved report unchanged. On their reply after that, whatever it says, ask the
checkpoint, or the outcome question after Pause here, with `ask_user`, still starting with its save sentence below and
carrying its bounded summary.

The checkpoint question starts with "Report saved at `<full path>`.", "The
announced report was not saved because `<folder>` is now in a git working
tree.", "Reports are off for this session.", or, after a failed write, its failure
reason. For a baseline, the
[Evaluate record](../../shared/evaluate-record.md#save-the-record) sentence
follows it. Saving off does not claim a
saved path or a git block. It states how many were reviewed, or that nothing
was, and any open lenient disagreement. When they asked to end without a
next-step choice, the outcome question states the save, skip or failure and
the reviewed count, and offers only **Pause here**.
