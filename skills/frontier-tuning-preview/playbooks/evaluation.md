# Evaluations and evidence-led feature recommendations

**Outcome:** a qualified baseline or an explicit explanation of missing evidence.
A poor behavior score can be a valid baseline. A completed ungraded run cannot.

Before submission, apply the [cost-choice contract](../references/conversation.md#cost-acceptance).
The selected **Accept cost and run** response accepts the plan; a typed
"yes" leaves it pending. Keep this separate from the user's request to evaluate.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | Inspect a known run, establish a missing baseline, or evaluate one approved candidate |
| Evidence | Exact run/target, sample and grading scope, relevant configuration, execution coverage and source/time |
| Next decision | Diagnose execution, calibrate measurement, refine instructions, probe inference, consider training or stop according to the evidence |
| Exit | A qualified result and one recommendation; inspection does not select a baseline, accept a candidate or authorize the next job |

Use the shared [evidence-to-action branches](evaluate.md#4-recommend-one-change) instead of
listing every tuning option. An expert's exact experiment request should enter
here directly when its prerequisites hold. If resources changed, follow
[change impact](../references/evidence.md) before assuming continuity.

Read [the evidence contract](../references/evidence.md) before interpreting
results or making a comparison.
Use [the compact evidence and improvement workflows](../references/cli.md)
to avoid repeated raw-payload shape probes. Keep tool status, virtualization,
actual response, grades and coverage together before a business-effect claim.
Use [CLI result interpretation](../references/cli.md#result-interpretation):
a generic job read (`jobs.diagnostics`) is not evaluation diagnostics, and a
pending execution response is not a new evaluation.

The objective is successful task completion in real life. Before actual results,
prepare the requested run or report its observed status; do not judge unseen
output or prescribe optimization or extra evaluations. Once results are read,
assess the output and executed path against the agreed task. A satisfactory
result with no need for further tuning is a valid endpoint, not a failure to
find uplift.

After reviewing the first evaluation, explicitly recommend the
[Frontier Tuning feature](evaluate.md#4-recommend-one-change) motivated by its actual failures:
[`Simple`, `BestOfN` or `TreeSearch`](harness-tuning.md) (an MCTS hypothesis
for an observed poor branch), Skill refinement for missed task steps, or
Rubric refinement for incorrect judgments. Use Rubric generation from actual
instructions when quality checks are missing. Missing evidence calls for the
appropriate read or first evaluation, not a speculative method recommendation.

Carry the agreed evaluation scope, settings and job count as
[keep approvals separate](../references/cli.md#approval-and-recovery)
describes. A low/high score or "what next?" never adds another run or a
provider poller.

## Choose what to learn

Start from the user's goal, not a model picker or a CLI command. Explain only
the relevant distinction; if the conversation already establishes the goal,
recommend that evaluation rather than asking the person to choose again.
A native trial is a separate valid request: it can run one agreed prompt without
a saved dataset. Quick pairs checks with optimized inference; a standalone
Simple trial is also valid. Use [Simple, BestOfN or TreeSearch](harness-tuning.md)
for that path, with its possible real business effects. Do not silently replace
a requested scored evaluation with an ungraded runtime trial, or vice versa.

| Question | Suitable evaluation | What it does not establish |
| --- | --- | --- |
| Does the agent make the right decision? | Supplied-facts cases covering contrasting rules, ambiguity and failures | Mailbox retrieval, tracker matching or other workflow steps bypassed by supplied context |
| Can it carry out the intended workflow? | A bounded request using the skill's real entry point, authorized tools and required sources | Unexercised success paths, discovery outside the agreed scope or permission for external writes |
| Did a change make it better? | Baseline and candidate on the same cases and applied quality checks, with relevant dependencies controlled | A causal improvement when several variables or the grading instrument changed |

For mailbox automation, a sample prompt for the first read-only evaluation can
ask the agent to read one approved request/thread, match the tracker record,
retrieve the approved template and return proposed changes/text. Do not insert
all the answers into its prompt
and then describe it as a mailbox evaluation. "Find new requests" also exercises
discovery: define what counts as new and the selection boundary in the skill
before claiming that a selected-request evaluation covers it. Follow
[task-derived samples](../references/authoring.md).

Check the actual prerequisites conversationally: saved skill and quality
checks, an eligible provider sample with the intended prompt and inputs, required
sources/tool path and supported settings. A local-only sample is not uploaded.
If a known prerequisite is missing, say what and help prepare it. If runtime
retrieval is still unobserved, identify it as something the first bounded
evaluation will investigate, not proven readiness or a universal reason to block evaluation.

Use one supported model with `Simple` for the first evaluation unless the person
specified another experiment. This starting configuration is not an optimization
verdict or a promise of one tool call. Do not offer a speculative method menu
before results. Explicit strategy/model experiments enter
[Harness tuning](harness-tuning.md) directly without redefining task success.

Present a concrete recommendation before execution: name the task or skill
entry point, representative sample and required input/tool path, applied quality
checks, exact sample scope, Simple baseline, and what the run will and will not
establish. If retrieved evidence is used because the live source is unavailable,
identify the run as testing synthesis and grounding rather than retrieval.
When the process already establishes these choices, proceed instead of asking
the person what kind of evaluation to run.

## Design the evaluation

When someone asks to build an eval, or the samples and checks can't yet measure
what the owner cares about, follow [Build an eval](../references/eval-design.md):
a short interview, samples sourced from real work first, quality checks written
as checkable claims, a grader check on the first run and a baseline with
repeats. It is optional: a first evaluation can use the existing samples and
checks. The baseline can serve as round 0 of a
[measured hill climb](../references/hill-climbing.md), and stopping at a
satisfactory baseline is a valid outcome.

## Plan and observe

Name the action accurately: a graded evaluation is not a runtime inference
request. If the requested inference path is unavailable, explain and review a
supported first evaluation as a different action rather than silently replacing it.

1. Resolve the exact workspace and candidate. Read the intended skills,
   sample membership/roles, rubric criteria and relevant model/harness settings.
   Identify live data dependencies and what is controlled or still unknown.
2. Reuse the agreed sample scope, configuration, spend and effect boundary.
   Explain only material new choices or missing prerequisites. No optimistic
   cost/ETA or hidden whole-workspace default. Instructions prohibiting writes
   are not proof that the execution path technically suppresses them.
3. Start the run with this exact form. Repeat `--sample-id` for each agreed case.
   For several models, repeat `--base-model`. Add `--per-model` only when one job
   per model was agreed; without it they form one blended job:
   `frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<model-id>" --sample-id "<sample-id>" --strategy "Simple"`.
   [The recipes](tuning-flows.md) cover other strategies and comparisons. With `--per-model`, report every returned job;
   never report only the first while presenting the whole comparison. Right
   after the start, read no status and look for no wait command. With background
   commands, start the waiter in step 5. Without them, report the receipt, tell the
   person to ask for an update, and end the turn.
4. Preserve the actual returned job/run IDs, requested settings and submission
   time. The returned receipt establishes the run: show its status and identity
   in chat without a separate status read. Quietly verify before claiming success.
   A known pre-dispatch refusal preserves the unused request/target; an unknown
   actual effect requires exact reads, not another submission. Honor cancellation.
5. Without background commands, the `evaluate start` receipt is the run's
   current status, and a status read right after it only repeats it. Report the
   receipt, tell the person to ask for an update when they want one, and end the
   turn. Read `evaluate status "<run-id>"` only after they ask, even if they asked
   to see results when it finishes.
   Otherwise start one [evaluation waiter](../references/cli.md#wait-for-an-evaluation)
   per returned job as an attached background command, then end the turn without
   reading or waiting on its output.
   The agent issues no status reads of its own while a waiter runs, unless
   the person asks. When the host reports that a waiter exited, act on its
   [exit code](../references/cli.md#wait-for-an-evaluation); after success, read
   `evaluate results "<run-id>" --samples --schema samples-v1`, and for a Baseline
   continue [Baseline review](evaluate.md#2-review-answers-and-quality-checks) in
   the order that exit code gives. Read job-list state, detailed results
   and diagnostics as separately timed observations. Derive elapsed time from
   the evaluation's `CreatedAt` (`+00:00` UTC) against the current UTC time, as in
   [While a run is in progress](tuning-flows.md#while-a-run-is-in-progress).
   An identified run is not replaced with the first row in a bounded list.
6. Use [Troubleshooting](troubleshooting.md) if progress disagrees, grading is
   absent, or phases regress. Do not change instructions to treat a startup fault.

`--per-model` submits one job for each selected model, including a single-model
request. Agree the total job count. Multiple models without `--per-model` form
one candidate-set job with a blended score, not one score per model.

Use `evaluate start` with exact `sampleIds`. Record the
selected roles, associated skills and quality checks, and include an exact
`SkillId` when the comparison is skill-scoped. Never fall back to the whole
workspace or a count limit. Selected IDs are not immutable contents: record
relevant source versions and inspect actual execution before comparing.

`evaluate start` resolves `baseModels` against the catalogue and sends a base
row's catalogue `Name` as the job's `BaseModelName`, or a fine-tuned row's
(`IsFineTuned: true`) `Id`: its checkpoint `Name` is refused with HTTP 400
`ER07011` before a job is created ([fine-tuned model identity](model-tuning.md#fine-tuned-model-identity),
[evaluation requests](../references/cli.md)).
After `ER07011`, no job exists: check the row's `IsFineTuned` flag and
identifier, correct it and submit the same agreed job once.

For generated candidates, use `samples generate`: start one requested
generation job and read its exact status. A task-local CSV
download (`samples download`) is routine transport, not another storage question; preserve unrelated
files and explicit no-storage preferences. Curate the result before population.

Reserve final validation samples before any earlier skill/rubric refinement or
training. Never feed those samples to an optimizer, tune against their results
and still call them an untouched final holdout. Development/calibration cases
are appropriate for iterative follow-ups. Verify actual membership rather
than relying on Evaluation labels or count caps.

## Advanced execution-path checks

For a requested advanced study or non-default execution route, establish the
following dimensions from the supported CLI and actual execution evidence.
Keep unavailable controls explicit; these are not assumed CLI parameters or
a questionnaire for an ordinary first evaluation.

| Dimension | Record explicitly |
| --- | --- |
| Execution arm | Direct skill, routing probe plus direct skill, direct plus orchestrated execution, or orchestrated-only |
| Tool path | The observed execution route and whether effects are virtualized on that exact path |
| Model roles | Root-orchestrator model, skill model, strategy-grader model and canonical output grader; do not collapse them to one model label |
| Grading | `batch` or `per_rubric`, evaluated output/trajectory, and search-grade retention |
| Matrix membership | Baseline and challenger inclusion, skill variant, model, sample and execution arm |

An end-to-end study may include a direct control arm and therefore additional
work. Keep each arm's results separate rather than treating it as a blended
multi-model run. If the current builder cannot represent a required choice,
report a missing adapter; do not silently drop the choice or inherit an unknown
default. Confirm workspace/default-skill initialization before diagnosing a
pending prerequisite as an instruction or grading defect.

## Inspect the result

Workspace snapshot counts describe captured resources, not the samples actually
executed. Establish materialized IDs and roles from execution/results before
claiming that training samples or every workspace sample ran.

Read completed executions, numeric grading coverage, rubric reasoning and
tool trajectories. Use execution diagnostics with the owning evaluation ID
when flat/attempt scope or effective instructions need investigation.

Separate at least these findings in the report:

| Finding | Required distinction |
| --- | --- |
| Lifecycle | Job/list/result/diagnostic statuses and disagreements, with source/time |
| Behavior measurement | Provider aggregate, numeric rubric/sample coverage and missing/skipped/error detail |
| Grading stage | Search-node selection, winning candidate, final skill output and final orchestrator output are separate measurements |
| Task outcome | Actual recorded tool operations, failures/recovery and suppressed steps |
| Success-path coverage | Only paths actually exercised, not implied by a high grade |
| Evidence limits | Unread/truncated/historical-input/attempt-scope gaps and virtualization |

Preserve a `Completed` tool status even if output text suggests an error. Label
that interpretation locally and inspect subsequent recovery. Do not infer
checklist pass counts from a score, or retries from repeated flat entries.

Calls to `people__` or `Me` tools return identity/directory data, whatever
the model or strategy. Report the tool name and call count only, never the
returned identity details. Scope and redact CLI evidence before presenting it; see
[directory data in evaluation transcripts](model-tuning.md#the-me-connector-and-training-tools).

Report each rubric `Score` as returned, beside that rubric's declared
`ScoringScale` when one is returned, or say "declared scale not reported".
When the row declares 0–1, you may also
give it as a percentage of that scale (0.9375 → 93.8%).
Do not convert any other scale: a rubric declaring 1–5 has returned Score 0.5,
so that mapping is not established. Never present Score 1.0 as the scale's
maximum or write it as "x / Max". Report the declared scale and the
observed range together ("declared 1–5; observed 0.5–1") and flag the
mismatch when a score falls outside the declared range or every score of a
wider declared scale lies within 0–1; never show those scores as percentages
or rescale them.
`OverallScore` has no reported scale, so keep it as returned; when every
returned rubric declares the same scale (0–1 on reviewed clients), name that
rubric scale beside the headline. Give scores and observed ranges to
three decimals. Harness strategy fields in results echo
the requested configuration; say "provider-reported: not reported" for what
executed unless a field actually reports it.

In `evaluate results`, one sample can contain more than one graded skill
invocation. The provider's per-rubric `AvgScore` and
`SampleCount` count invocation rows, not distinct samples; for example, a
12-sample run can report 13 per-rubric rows. Per-sample results carry no
per-rubric `AvgScore`; read returned aggregates and per-sample rows through
`evaluate results`. Report that provider aggregate as
returned, and where the distinction matters add the sample-level value from
each sample's last graded invocation labelled computed locally. `RetryCount`
does not identify earlier invocations. A value of 1 alone does not establish
a retry or superseded attempt. Prefer the diagnostics'
`retriedSampleCount` and `totalResubmissions` when read. `RetryCount` 2 or
more, or a resubmission, may mean a grade from an earlier attempt.
Compare the reasoning with the response; an "excluding
retried" figure may not exist. A re-execution shows as a changed `ExecutionId`
for the same sample between reads (old IDs then read as not found) or
`totalResubmissions` above 0; report it as such, not as a new sample. The
summary's `gradeResponseMismatch` heuristic flags refusal-like reasoning beside
a substantive recorded response as "grader reasoning may not match the
recorded response"; it is a text heuristic, and scores are never changed.

A sample the agent answered without invoking its skill, typically a request
outside the skill's task, comes back skill-mismatched: the run's
`StatusMessage` counts it ("1 skill-mismatched"), `evaluate diagnostics`
reports `AllRubricsNotApplicable`, `totalResubmissions` and
`samplesNearRetryCap`, and the provider resubmits it up to its retry cap.
Report the sample as not graded, never as zero or a pass, and keep
should-not-fire cases within the skill's task
([draft the samples](../references/eval-design.md)).

Identify the subject, execution arm, grader configuration and stage of each
grade. A search reward or `winner_grade` is not final canonical evaluation,
even when search reused the same grader. A routing-probe result does not prove
the routed skill executed. Skipped, crashed or timed-out grading stays an
explicit missing/error outcome, not a fallback numeric score.

The operational lessons include completed runs with no rubric scores, and a
perfect behavior grade while a prerequisite write failed and drafting was
suppressed. Neither supports an end-to-end success claim. These are patterns
to inspect, not assertions that a particular connector is currently broken.

A perfect score is not by itself evidence that the sample was too easy or that
the rubric needs changing. Read the actual response and execution first.
Similarly, do not manufacture a shortcoming just to justify hill climbing.
If the result meets the agreed task requirements, retaining the current
solution is an appropriate recommendation. If only a simulated path was
exercised, name the missing real-world evidence without presenting another
tuning experiment as a substitute for it.

While a run is pending or its trace is unread, report the approved boundaries
and observed coverage, not a claim that no external action occurred. A knowledge
association or a source count does not establish actual template retrieval;
inspect the executed path before claiming that step worked.

Use runtime/orchestrator evidence for reported tool failures. A high grade may
correctly describe failure handling; it is not generic task success. If grading
was intended to measure completion, calibrate that criterion rather than
silently lower the provider score. Establish missing or mismapped criteria
before treating grader attention/dilution as a cause.

## Compare and finish

Only subtract compatible results under the evidence contract. Different
sample coverage, changed policy/rubrics or unknown historical inputs preserve
individual scores without a delta. Label any qualified local subset analysis;
never silently average it into the provider aggregate.
Per-rubric deltas can be noisy when provider aggregates count earlier
invocation rows; call out the row/sample basis before treating a small
difference as a behavior change.

Show the identified evaluation's answers, grader reasoning and status in chat.
For a Baseline review, start with the [results table and usage](../references/baseline-review.md).
Inspection, comparison baseline and acceptance are separate choices. Do not
add a second chat polling loop or silently monitor other jobs.
If the detail is unread, report the gap without a performance verdict.

**Return:** the run ID, supported baseline verdict, observed behavior and tool
outcomes, coverage and uncertainty. Recommend the next decision in chat, or
continue only the next already-authorized fixed plan step when its prerequisites
hold. Do not launch another run merely because the score is low, null or perfect.
If the run failed, partly failed or looks unexpected, diagnose it and ask before
any additional billable run; see
[a paid run failed](troubleshooting.md#a-paid-run-failed-partly-failed-or-looks-unexpected).
