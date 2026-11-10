# Run an evaluation

**Outcome:** the agreed evaluation submitted and watched, or its progress
reported, within the accepted plan.

When arriving from Setup, require its recorded confirmation that setup is
complete. Reuse unchanged confirmed resources or a usable existing baseline.
Explain the selected examples, model, strategy and repetition count in plain
language, and respect an explicitly agreed smaller run count. For a progress
request, read the existing job.

When the user asks for an exact experiment and
its prerequisites hold, start here directly. If resources changed, follow
[change impact](../../shared/evidence.md) before assuming continuity.

Carry the agreed evaluation scope, settings and job count. A low or high score
or "what next?" never adds another run or a provider poller.

## Choose what to learn

Start from the user's goal, not a model picker or a CLI command. Explain only
the relevant distinction; if the conversation already establishes the goal,
recommend that evaluation rather than asking the person to choose again.
A native trial is a separate valid request. It can run one agreed prompt
without a saved dataset. The Quick recipe pairs checks with optimized
inference; a standalone Simple trial is also valid. Use [Simple, BestOfN or TreeSearch](../../shared/native-trial.md)
for that path, with its possible real business effects. Do not silently replace
a requested scored evaluation with an ungraded runtime trial, or vice versa.

| Question | Suitable evaluation | What it does not establish |
| --- | --- | --- |
| Does the agent make the right decision? | Supplied-facts cases covering contrasting rules, ambiguity and failures | Retrieval, record matching or other workflow steps bypassed by supplied context |
| Can it carry out the intended workflow? | A bounded request using the skill's real entry point, authorized tools and required sources | Unexercised success paths, discovery outside the agreed scope or permission for external writes |
| Did a change make it better? | Baseline and candidate on the same cases and applied rubrics, with relevant dependencies controlled | A causal improvement when several variables, the checks or the grader changed |

To test a workflow step, let the sample prompt make the agent do it, such as
reading a request or retrieving a record. Do not put the step's answer in
the prompt and then describe the run as testing that step. A prompt such as
"find new requests" also exercises discovery. Define in
the skill what counts as new and the selection boundary before claiming that
an evaluation of selected requests covers it. Follow
[task-derived samples](../../shared/environment-operations.md#save-resources).

Check the actual prerequisites conversationally: saved skill and quality
checks, an eligible provider sample with the intended prompt and inputs, the
required sources and tool path, and supported settings. A local-only sample is
not uploaded.
If a known prerequisite is missing, say what and help prepare it. If runtime
retrieval is still unobserved, identify it as something the first bounded
evaluation will investigate, not proven readiness or a universal reason to block evaluation.

Use one supported model with `Simple` for the first evaluation unless the person
specified another experiment. This starting configuration is not an optimization
verdict or a promise of one tool call. Do not offer a speculative method menu
before results. Explicit strategy or model experiments go straight to
[Inference](../../frontier-tuning-optimize/references/inference.md) without redefining task success.

Present a concrete recommendation before execution: name the task or skill
entry point, representative sample and required input and tool path, applied
quality checks, exact sample scope, Simple baseline, and what the run will and
will not establish. If you use retrieved evidence because the live source is
unavailable, identify the run as testing synthesis and grounding rather than
retrieval.
When the process already establishes these choices, proceed instead of asking
the person what kind of evaluation to run.

## Design the evaluation

When someone asks to build an eval, or the samples and checks can't yet measure
what the owner cares about, follow [Build an eval](eval-design.md):
a short interview, samples sourced from real work first, rubrics written
as checkable claims, a grader check on the first run and a baseline with
repeats. It is optional. A first evaluation can use the existing samples and
checks. The baseline can serve as round 0 of a
[measured hill climb](../../frontier-tuning-optimize/references/skill-tuning.md#hill-climb), and stopping at a
satisfactory baseline is a valid outcome.

## Plan and observe

Name the action accurately. A graded evaluation is not a runtime inference
request. If the requested inference path is unavailable, explain and review a
supported first evaluation as a different action rather than silently replacing it.

1. Resolve the exact workspace and candidate. Read the intended skills,
   sample membership and roles, rubric criteria and relevant model and harness
   settings. Identify live data dependencies and what is controlled or still
   unknown. For a baseline, read the criteria with `rubrics list --skill-id`
   before the first `evaluate start`; that one read also serves as the
   [Evaluate record's](../../shared/evaluate-record.md#rubric-version)
   snapshot of the checks that grade the run. Then read the skill's
   latest record's `validationSampleIds`. Leave those samples out of a
   development run, and name in the plan the samples that stay held back for
   the final check, without their requests or results. Before a baseline while no hold-back is agreed or
   explicitly declined, recommend the [hold-back](../../shared/hold-back.md)
   when one is due. Ask it as its own
   [question](../../shared/conversation.md#questions) before showing the plan,
   so the plan reflects its answer.
   A line in the plan or an answer to the cost question doesn't decide it.
2. Reuse the agreed sample scope, configuration, spend and effect boundary.
   Explain only material new choices or missing prerequisites, and state the
   plan as examples × repeats, such as 6 examples × 3 repeats. Do not give an
   optimistic cost or ETA, or apply a hidden whole-workspace default.
   Instructions prohibiting writes are not proof that the execution path
   technically suppresses them.
3. Start the run and each agreed repeat as
   [start an evaluation](../../shared/evaluation-start.md) says.
   [The recipes](../../frontier-tuning-optimize/references/optimization.md#quick-light-and-deep) cover other strategies and comparisons. Right
   after each start, read no status and look for no wait command. The
   [CLI contract](../../shared/cli.md#wait-for-an-evaluation) sets the order of
   submissions, waiters and the end of the turn; step 5 applies it.
4. Preserve the actual returned job and run IDs, requested settings and
   submission time. The returned receipt establishes the run, so show its
   status and identity in chat without a separate status read. Quietly verify
   before claiming success.
   A known pre-dispatch refusal preserves the unused request and target; an
   unknown actual effect requires exact reads, not another submission. Honor
   cancellation.
5. Without background commands, follow the
   [no-waiter rule](../../shared/cli.md#wait-for-an-evaluation).
   Otherwise, start one
   [evaluation waiter](../../shared/cli.md#wait-for-an-evaluation) per returned
   job as an attached background command, then end the turn without reading or
   waiting on its output. This is the only step that starts a waiter. Never
   re-enter it for a progress message, after a status read or after that waiter
   exits.
   The agent issues no status reads of its own while a waiter runs, unless
   the person asks. When the host reports that a waiter exited, act on its
   [exit code](../../shared/cli.md#wait-for-an-evaluation); after success, read
   `evaluate results "<run-id>" --samples --schema samples-v1`, and for an Evaluate
   continue with the [results turn](results-review.md#results-turn).
   Read job-list state, detailed results
   and diagnostics as separately timed observations. Derive elapsed time from
   the evaluation's `CreatedAt` (`+00:00` UTC) against the current UTC time, as in
   [elapsed time](../../shared/evidence.md#elapsed-time).
   Never replace an identified run with the first row of a bounded list.
6. Use [failure diagnosis](../../shared/evaluation-failures.md) if progress disagrees, grading is
   absent, or phases regress. Do not change instructions to treat a startup fault.

Use `evaluate start` with exact `sampleIds`. Record the
selected roles, associated skills and rubrics, and include an exact
`SkillId` when the comparison is skill-scoped. Never fall back to the whole
workspace or a count limit. A selected ID does not freeze its contents, so
record the relevant source versions and inspect the actual execution before
comparing.

For a fine-tuned model, pass the identifier the
[CLI contract](../../shared/cli.md#common-operations) gives for `ER07011`.

## Usage estimate for the next run

The choice dialog shows only its question, so before another evaluation put
one estimate line in the cost question, before "Cost is not available.".
Use the most recent job, from a completed Evaluate, in which every example was
measured; each repeat is its own job. Sum each counter listed in
[What this run used](results-review.md#what-this-run-used) over that job's examples only. Then
multiply by the planned examples, divided by that job's measured examples,
times the planned jobs per example: the repeats, times the models when
`--per-model` runs one job per model. A candidate set without `--per-model` is
one job per repeat. For a job with 4 examples and 6 examples planned 3 times on
2 models with `--per-model`, multiply by 6 ÷ 4 × 3 × 2. Round to whole numbers. Label the line
"estimate from run `<job-id>`".

Without such a job, the line gives no estimate numbers and says why, such as
"No usage estimate: run `<job-id>` has unmeasured examples." The estimate is
usage, not a price.
