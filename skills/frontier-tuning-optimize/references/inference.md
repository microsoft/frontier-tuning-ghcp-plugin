# Inference: strategies, comparisons and Quick

**Outcome:** one requested native strategy trial or a qualified
comparison against a retained baseline, with separate quality and cost
eligibility. A search result never automatically starts training.

Read [the evidence contract](../../shared/evidence.md).

Before recommending a strategy change, read the first trial's or evaluation's
actual output, available per-rubric failures, coverage, tool traces and
effective configuration. When resuming, reuse the evaluation baseline from the
Evaluate record, as [reading the record](../../shared/evaluate-record-reading.md)
says, or the retained first trial for a trial-only comparison.
Aim to improve the observed failures and valid evaluation scores, not to choose
a method by task label alone.
When the person explicitly chooses an experiment,
help design a supported unmeasured probe without requiring a completed
baseline. Keep that request distinct from an evidence-led recommendation.
A satisfactory real-world task outcome can mean keeping the current
configuration with no further tuning. An explicit user experiment stays a
separate request; never infer one as the next step.

Recommend the named strategy that the first result motivates; don't wait for
the person to choose a harness name. `Simple` can test whether removing
observed wrong or unnecessary search steps improves the failed checks.
`BestOfN` can test whether candidate selection addresses the observed answer
failures. `TreeSearch` can test alternatives to an observed poor multi-step
branch. Do not infer variability or search benefit from an aggregate score
alone. Each is a hypothesis to measure on comparable cases, not a
quality, latency or cost promise. These change inference, not model weights.
For an **MCTS** request, follow the [MCTS rule](../../shared/native-trial.md#run-one-request).

Run a requested trial on one request as
[native trials](../../shared/native-trial.md) says.

## Quick: quality checks plus optimized inference

**No dataset is required.** Quick is quality checks plus optimized inference,
not a required preliminary `Simple` run. Preserve exact owner-supplied checks.
When new checks are part of the agreed Quick flow, generate them from the
saved instructions, review the selection and save it.

Read the current saved skill and checks. When the person agrees to generation, run
`rubrics generate --skill-id "<skill-id>" --yes` with explicit `-e`, then
read back `rubrics list --skill-id "<skill-id>"`.
Generation can change stored criteria and incurs service work. Review actual
check content and enabled states. Keep a partial or unknown result unresolved
until a read-back shows what happened; another generation needs agreement.

Then run the agreed request as a [native trial](../../shared/native-trial.md)
with `TreeSearch` or `BestOfN`. Select the agreed strategy rather than
running both.

### Optional: samples and a Simple comparison

Adding samples and a `Simple` comparison is an **optional measurement branch**,
not a requirement of Quick. When the person wants real samples and quality
checks, a graded comparison is available through the Evaluation path; do not
require those saved resources just to run an ordinary standalone native trial.
Save the reviewed sample prompts if needed; for more than a few, use
[one upload](../../shared/environment-operations.md#samples-and-knowledge).
Start each arm with `evaluate start`, passing `--base-model` as the
[CLI contract](../../shared/cli.md#common-operations) gives.
[Choose the cases](optimization.md#choose-the-cases) first;
the sample pairs below are illustrative:

```
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<evaluation-model-id>" --sample-id "<development-sample-a>" --sample-id "<development-sample-b>" --strategy "Simple"
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<evaluation-model-id>" --sample-id "<development-sample-a>" --sample-id "<development-sample-b>" --strategy "TreeSearch"
```

These are two separate evaluations, not an automatic follow-up to a native
trial. Keep the agreed job count and do not reuse their development cases as
an untouched final holdout. Sample generation is another provider job, not a
prerequisite. Generate samples only when the person wants them, then curate
the candidates before upload. Keep every sample a natural task request, with reusable procedure in
instructions, facts in context or tools and judgments in quality checks.
For an agreed BestOfN arm, set `strategy: "BestOfN"` with its positive
requested `bestOfN`; do not add `bestOfN` to Simple or TreeSearch.
Read each actual returned evaluation ID with `evaluate status` and `evaluate results`,
reporting [elapsed time](../../shared/evidence.md#elapsed-time).
Show the actual per-sample answers and grader reasoning in chat.

## Check the actual harness path

A strategy request doesn't establish what ran. `Simple` can still make several
tool calls or retries, and a `BestOfN` run's effective rollout count, grader
availability and branch cost need evidence.

`evaluate start`, `executions run` and `executions create` take `--best-of-n`
and, for `TreeSearch`, `--early-stop-score`; `tune start` takes neither.
No option sets beam width, depth, node, iteration or fork limits, or guidance.
Refinement jobs optimize proposals; these strategies configure
inference and evaluation. Neither is model-weight fine-tuning.
Per-job model arguments are enough for this comparison; don't change the
[persistent model selection](../../shared/cli.md#publication-and-model-selection)
to prepare it.

Check for a usable strategy grader and any reported fallback to Simple.
Record the requested and provider-reported strategies, and the strategy that
ran when available. Do not attribute Simple results or cost to
BestOfN or search just because the request named it.
Keep search-selection grades separate from the final evaluation grade.

## Plan one comparison

The person can agree on the exact, fixed comparison requests, settings and job count
up front, including the spend decision. Reuse that unchanged scope without
bookkeeping prompts.

1. Reuse a valid measured baseline when one exists and confirm the supported
   strategies. If none exists, offer the requested unmeasured probe or an
   agreed reference and candidate plan. Supported exploratory evaluation
   doesn't need a completed baseline first.
   Simple, BestOfN and TreeSearch describe execution configurations, not
   model-weight training or automatically comparable units of work.
2. Hold the base model, skill text, rubrics, grader and underlying data
   fixed. Specify the one strategy or rollout change and all known settings.
   If several dimensions change, describe a configuration comparison, not an
   isolated strategy effect.
3. Present the exact scope and known resource implications. A multi-model
   blended job differs from one job per model; both can contain many attempts.
   `--per-model` also accepts one model and returns one job in its per-model
   envelope. Without it, a multi-model request produces one blended job.
   Explain the one-job-versus-per-model scope before running and keep every returned job.
   When the comparison run has fewer repeats than its baseline, or either run
   has fewer than three, warn as
   [apply and evaluate](optimization.md#apply-and-evaluate-the-accepted-plan)
   says.
4. Use exact-target CLI calls on the one agreed request or explicit evaluation
   sample IDs: `run` as in the [native trial](../../shared/native-trial.md), or
   `evaluate start` as in the templates above.
   Never widen the scope from exact samples or a single request to a whole
   workspace. Preserve the `requested` configuration;
   neither an accepted request nor a model display name confirms what executed.
5. Carry the requested comparison through normal permissions.
   Ask only about material new scope or spend. Do not invent a grid search,
   resubmit, cancel or try an unlisted next strategy on your own.
   If a trial fails, partly fails or looks unexpected, diagnose it and ask
   before any additional billable trial; see
   [native execution recovery](../../shared/native-trial.md#native-execution-recovery).
6. Observe the returned run and [read its results](../../frontier-tuning-evaluate/references/read-results.md). Link the
   experiment to its actual run IDs, not to whichever runs came next in time.
7. Compare quality only when grading and coverage are comparable. Compare
   token cost only when it covers equivalent end-to-end work on both sides,
   including losing branches, grading and critic work, and retries where applicable.
   An unknown or partial cost rules out a final quality-cost frontier point,
   but it does not erase a valid quality result.
8. Measure task-response latency on comparable executions when latency is the
   goal. A local CreatedAt clock and overall job duration include
   different work and are not an inference-latency benchmark. Token totals are
   not currency without a separately established pricing model.

Compare the approved follow-up under
[keep, restore or review](optimization.md#keep-restore-or-review) before
recommending the next bounded change. Keep grading fixed; a higher score under
weaker criteria is not harness improvement.

## Use a probe to inform the training decision

A bounded inference-strategy comparison can help assess whether better outputs are
discoverable before proposing weight training. It is an optional diagnostic
route, not a required step for every user or every training request.

| Result | Next recommendation |
| --- | --- |
| Comparable quality lift with understood configuration | Discuss whether usable training data and the desired quality and cost trade-off justify a bounded training hypothesis |
| No lift, and the task meets the agreed requirements | Retain the satisfactory configuration; uplift is not required |
| No lift while the task still fails, or inconsistent grades | Diagnose the observed output, execution and grading before proposing a change; no lift alone does not identify the failure |
| Lift with incomplete cost or unknown runtime scope | Preserve the qualified quality observation; do not claim training ROI or a complete quality-cost frontier |
| The inference strategy already meets the goal at acceptable observed cost | Discuss retaining that configuration rather than escalating automatically |

Neither positive nor absent search lift is a calibrated predictor of fine-tuning
benefit. Training may not reproduce the search behavior or its gain. Historical experiments are not
universal admission rules for today's task. Describe
this as a heuristic and follow [Model tuning](model-tuning.md) only when its
separate data, method and approval prerequisites hold.

If the aim is to retain the chosen strategy's quality with less inference work, propose testing
that hypothesis rather than promising it: compare the original model with
Simple, the original model with the chosen strategy, and the actual tuned output with Simple
on the same appropriate benchmark. [Model tuning](model-tuning.md#test-the-quality-token-and-latency-hypothesis) separates the
weight effect from the serving-configuration trade-off.

**Return:** requested and observed configurations, quality and cost eligibility,
supported differences with attribution, and one recommended next decision. Do
not submit another experiment from that recommendation alone.
