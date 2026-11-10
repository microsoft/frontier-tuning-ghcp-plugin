# Read evaluation results

**Outcome:** a qualified baseline or an explicit explanation of missing evidence.
A poor behavior score can be a valid baseline. A completed ungraded run cannot.

Read [the evidence contract](../../shared/evidence.md) before interpreting
results or making a comparison.
Use [the compact evidence and improvement workflows](../../shared/cli.md)
to avoid repeatedly probing the shape of raw payloads. Keep tool status,
virtualization, actual response, grades and coverage together before claiming
a business effect.
Use [CLI result interpretation](../../shared/cli.md#result-interpretation).
A generic job read (`jobs.diagnostics`) is not evaluation diagnostics, and a
pending execution response is not a new evaluation.

The objective is successful task completion in real life. Before actual results,
prepare the requested run or report its observed status; do not judge unseen
output or prescribe optimization or extra evaluations. Once results are read,
assess the output and executed path against the agreed task. A satisfactory
result with no need for further tuning is a valid endpoint, not a failure to
find uplift.

When rubrics are missing, follow the
[shared authoring choice](../../shared/conversation.md#guide-the-conversation).
Missing evidence calls for the appropriate read or first evaluation, not a
speculative method recommendation.

## Inspect the result

Workspace snapshot counts describe captured resources, not the samples actually
executed. Establish materialized IDs and roles from execution and results before
claiming that training samples or every workspace sample ran.

Read completed executions, numeric grading coverage, rubric reasoning and
tool trajectories. Use execution diagnostics with the owning evaluation ID
when flat or attempt scope, or effective instructions, need investigation.
When a diagnostics read is unavailable, follow
[unavailable diagnostics](../../shared/evidence.md#unavailable-diagnostics).
Tie each grade to its check as
[check identity](../../shared/evidence.md#check-identity) defines.

Separate at least these findings in the report:

| Finding | Required distinction |
| --- | --- |
| Lifecycle | Job, list, result and diagnostic statuses and their disagreements, with source and time |
| Behavior measurement | Provider aggregate, numeric rubric and sample coverage, and missing, skipped or error detail |
| Grading stage | Search-node selection, winning candidate, final skill output and final orchestrator output are separate measurements |
| Task outcome | Actual recorded tool operations, failures and recovery, and suppressed steps |
| Success-path coverage | Only paths actually exercised, not implied by a high grade |
| Evidence limits | Gaps from unread, truncated, historical-input or attempt-scope evidence, and virtualization |

Preserve a `Completed` tool status even if output text suggests an error. Label
that interpretation locally and inspect subsequent recovery. Do not infer
checklist pass counts from a score, or retries from repeated flat entries.

Give `people__` and `Me` tool calls by name and count only, as
[directory data](../../shared/directory-data.md) says.

Report each rubric `Score` as returned, beside that rubric's declared
`ScoringScale` when one is returned, or say "declared scale not reported".
Apply [scale fit](../../shared/evidence.md#scale-fit) to each score.
`OverallScore` has no reported scale, so keep it as returned. When every
returned rubric declares the same scale (0 to 1 on reviewed clients), name
that rubric scale beside the headline. Give scores and observed ranges to
three decimals. Harness strategy fields in results echo the requested
configuration; say "provider-reported: not reported" for what executed unless
a field actually reports it.

In `evaluate results`, one sample can contain more than one graded skill
invocation. The provider's per-rubric `AvgScore` and
`SampleCount` count invocation rows, not distinct samples; for example, a
12-sample run can report 13 per-rubric rows. Per-sample results carry no
per-rubric `AvgScore`; read returned aggregates and per-sample rows through
`evaluate results`. Report that provider aggregate as returned. Where the
distinction matters, also give the sample-level value from each sample's last
graded invocation, labelled "computed locally".

`RetryCount` does not identify earlier invocations. A value of 1 alone does
not establish a retry or superseded attempt. When you have read the
diagnostics, prefer their `retriedSampleCount` and `totalResubmissions`.
`RetryCount` 2 or more, or a resubmission, may mean a grade from an earlier
attempt. Compare the reasoning with the response; an "excluding retried"
figure may not exist. A re-execution shows as a changed `ExecutionId` for the
same sample between reads (old IDs then read as not found) or as
`totalResubmissions` above 0; report it as such, not as a new sample.

The summary's `gradeResponseMismatch` heuristic flags refusal-like reasoning
beside a substantive recorded response as "grader reasoning may not match the
recorded response". It is a text heuristic, and scores are never changed.

Identify the subject, execution arm, grader configuration and stage of each
grade. A search reward or `winner_grade` is not final canonical evaluation,
even when search reused the same grader. A routing-probe result does not prove
the routed skill executed.

Known patterns include completed runs with no rubric scores, and a perfect
behavior grade while a prerequisite write failed and drafting was suppressed.
Neither supports an end-to-end success claim. These are patterns to inspect,
not assertions that a particular connector is currently broken.

A perfect score is not by itself evidence that the sample was too easy or that
the rubric needs changing. Read the actual response and execution first.
If the result meets the agreed task requirements, retaining the current
solution is an appropriate recommendation. If the run exercised only a
simulated path, name the missing real-world evidence without presenting
another tuning experiment as a substitute for it.

While a run is pending or its trace is unread, report the approved boundaries
and observed coverage, not a claim that no external action occurred. A knowledge
association or a source count does not establish actual template retrieval;
inspect the executed path before claiming that step worked.

Use runtime or orchestrator evidence for reported tool failures. A high grade
may correctly describe failure handling; it is not generic task success. If
grading was intended to measure completion, calibrate that criterion rather
than silently lower the provider score. Establish missing or mismapped
criteria before treating grader attention or dilution as a cause.
A recorded tool call that returned an access denial, such as HTTP 403, reached
none of its data, whatever its connector settings or discovered schema show.
Say so, and name a permission review for the identity that made the call, with
the source's owner or an administrator, as the next step.

## Unscored runs

Sort refused, failed and ungraded runs and keep them out of the scores as
[unscored runs](../../shared/evidence.md#unscored-runs) defines, and explain
them before any score.

A sample unscored in every repeat, with two or more repeats, is likely broken
rather than a quality signal, because nothing about the skill could be learned
from it. Judge from the request, the answer and the errors whether the sample
itself is at fault: outside the skill's task, needing a tool or data the ALE
lacks, or unanswerable as written.

Write one sentence that calls the sample "likely broken" and names its kind,
such as refused, and its cause in each repeat. When the sample is at fault,
the same sentence names **Improve the evaluation** as the step that replaces
or rewrites it. Without that step the person has no way to fix the sample.
When a tool, connector or service error caused it, route it to no sample fix
and diagnose it as a [failure](../../shared/evaluation-failures.md) instead.

Route only that sample. A sample scored in some repeat is not broken, so
explain its unscored run on its own, outside the route. Keep a replacement
should-not-fire case within the skill's task
([draft the samples](eval-design.md)).

## Compare and finish

Compare runs, and label a paired delta against a baseline, as
[compare runs](../../shared/evidence.md#compare-runs) defines.

Show the identified evaluation's answers, grader reasoning and status in chat.
For an Evaluate review, start with the [results table and usage](results-review.md).
Inspection, comparison baseline and acceptance are separate choices. Do not
add a second chat polling loop or silently monitor other jobs.
If the detail is unread, report the gap without a performance verdict.

**Return:** the run ID, supported baseline verdict, observed behavior and tool
outcomes, coverage and uncertainty. Recommend the next decision in chat, or
continue only the next already-authorized fixed plan step when its prerequisites
hold. Do not launch another run merely because the score is low, null or perfect.
If the run failed, partly failed or looks unexpected, diagnose it and ask before
any additional billable run; see
[failure diagnosis](../../shared/evaluation-failures.md).
