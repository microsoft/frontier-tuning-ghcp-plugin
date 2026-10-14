# Simple, BestOfN and TreeSearch trials and comparisons

**Outcome:** one requested native strategy trial or a qualified
comparison against a retained baseline, with separate quality and cost eligibility.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | An inference hypothesis, an explicit strategy experiment or a justified probe before considering training |
| Evidence | Exact scope, current model/instrument and supported strategy/grader path; improvement claims additionally need a usable baseline and comparable work coverage |
| Next decision | One bounded strategy comparison, configuration diagnosis or a stop if the evidence cannot answer the question |
| Exit | Separate quality/cost findings and one recommendation; a search result never automatically starts training |

Read [the evidence contract](../references/evidence.md).

For an agent-recommended strategy change, read the first trial or evaluation's actual output,
available per-rubric failures, coverage, tool traces and effective configuration first;
reuse the established task baseline on resume. Aim to improve the observed
failures and valid evaluation scores, not to choose a method by task label alone.
When the person explicitly chooses an experiment,
help formulate a supported unmeasured probe without requiring a completed
baseline; keep that request distinct from an evidence-led recommendation.
A satisfactory real-world task outcome can mean
retaining the current configuration with no further tuning. An explicit user
experiment remains a separate request, not an automatically inferred next step.

Proactively recommend the named strategy motivated by that first result rather
than waiting for the person to choose a harness name. `Simple` can test whether
removing observed wrong or unnecessary search steps improves the failed checks;
`BestOfN` can test whether candidate selection addresses the observed answer
failures; `TreeSearch` can test alternatives to an observed poor multi-step
branch. Do not infer variability or search benefit from an aggregate score
alone. Each is a hypothesis to measure on comparable cases, not a
quality, latency or cost promise. These change inference, not model weights.
For an **MCTS** request, discuss the supported `TreeSearch` path and qualify the
actual algorithm; do not invent MCTS/UCT semantics or unsupported controls.

## Native trial on one request

A native trial runs one agreed request through `Simple`, `BestOfN` or
`TreeSearch` without requiring a saved dataset. These names configure inference,
not model weights. Quick combines quality checks with optimized `TreeSearch`
or `BestOfN`; a standalone `Simple` trial remains a valid alternative.
Honor the requested strategy and do not add generation or change grading for a
standalone trial. A first result is not an optimization verdict; the optional recipes live in
[tuning flows](tuning-flows.md).

Run `run --query "<request>" --model "<model-id>" --strategy "<strategy>" --wait`
with the exact `-e` ([the recipe](tuning-flows.md#quick-quality-checks-plus-optimized-inference)),
then read `executions get "<execution-id>"`. Current public runtime uses
workspace orchestration; agree that route and inspect the skill actually used.
When Quick needs generated checks, use the CLI rubric generation workflow.

Model inputs resolve catalogue IDs/readable names to exact `TrainingModels.Id`
for the run's `models`, not the evaluation-job `Name`. Preserve the requested
name and resolved ID without substituting a different model. See
[runtime model identity](../references/cli.md).

Native runtime may cause real business effects; it does not inherit evaluated
virtualization. Comparing strategies on the same request can repeat real
actions, so account for that material effect as well as extra model work.
Instructions alone cannot guarantee read-only or synthetic execution. If such
a strict guarantee is required and enforcement is unavailable, explain that
specific gap rather than promise safety or silently substitute a different run.
Explicit read-only/synthetic boundaries remain blocked, never silently widened.
Do not drop the requested boundary to obtain a runnable request.
Other operations retain their own support and permission requirements.

A graded comparison remains available through the Evaluation path when actual
samples and quality checks are wanted. Do not require those saved resources
merely to run an ordinary standalone native trial.

| Inference request | What the playbook covers | What is not established |
| --- | --- | --- |
| `Simple` | Non-search harness configuration | Not a guarantee of one execution, one tool call or no retries |
| `BestOfN` | Requested candidates and selection, using positive `bestOfN` | Effective rollout count, grader availability and complete branch cost need evidence |
| `TreeSearch` | The supported strategy request; source-specific search behavior | No invented MCTS/UCT guarantee or unsupported beam/depth/fork controls |
| Multiple models / `perModel` | One candidate-set job versus separate jobs per model | Not a substitute for static/round-robin/beam-least-used runtime selectors |

The [CLI contract](../references/cli.md) describes supported
parameters. Refinement jobs optimize proposals; these strategies configure
inference/evaluation. Neither is model-weight fine-tuning.
The [model configuration contract](../references/cli.md#adopt-and-use)
also distinguish a filtered catalogue from model selection. `models set`
changes future workspace inference persistently; per-job model arguments do
not. Do not change the selected set merely to prepare this comparison.

A person can agree
the exact fixed comparison requests, settings and job count upfront, including
their spend decision. Reuse that unchanged scope without bookkeeping prompts;
see [keep approvals separate](../references/cli.md#approval-and-recovery).

## Check the actual harness path

Use the [CLI contract](../references/cli.md) to distinguish supported strategy
controls from internal implementation settings. Beam width,
depth/node/iteration/fork limits and guidance controls are not exposed options.
CLI 1.0.14 exposes
`--best-of-n` and, for TreeSearch, `--early-stop-score` on `evaluate start`,
`executions run` and `executions create`; `tune start` takes neither.
Retrospective beam/reflection search is not evidence of textbook
UCT/MCTS. Newer model selectors or default values need their own deployed-path
confirmation.

Check for a usable strategy grader and any reported fallback to Simple.
Record requested
versus provider-reported strategy, and any actually instantiated strategy when
available; do not attribute Simple results or cost to BestOfN/search merely
because the request named it. Static, round-robin and beam-least-used model
selection are distinct from one model per evaluation job.
Keep search-selection grades separate from the final evaluation grade.

## Plan one comparison

1. Reuse a valid measured baseline when one exists and confirm the supported
   strategies. If it is missing, offer the requested unmeasured probe or a
   agreed reference/candidate plan; a completed baseline is not
   a gate on supported exploratory evaluation.
   Simple, BestOfN and TreeSearch describe execution configurations, not
   model-weight training or automatically comparable units of work.
2. Hold the base model, skill text, evaluation instrument and underlying data
   fixed. Specify the one strategy/rollout change and all known settings.
   If several dimensions change, describe a configuration comparison, not an
   isolated strategy effect.
3. Present the exact scope and known resource implications. A multi-model
   blended job differs from one job per model; both can contain many attempts.
   `--per-model` also accepts one model and returns one job in its per-model
   envelope. Without it, a multi-model request produces one blended job.
   Keep every returned job and explain the actual scope before cost acceptance.
   No hard cost ceiling unless the service enforces it.
4. Use exact-target CLI calls (`run` or `evaluate start`) on the one agreed request or
   explicit evaluation sample IDs, following [the recipes](tuning-flows.md).
   Never widen the scope from exact samples or a single request to a whole
   workspace. Preserve `requested` configuration;
   neither an accepted request nor a model display name confirms what executed.
5. Carry the requested comparison through normal permissions.
   Ask only about material new scope or spend. No autonomously invented grid
   search, resubmit, cancellation or unlisted next strategy is authorized.
   If a trial fails, partly fails or looks unexpected, diagnose it and ask
   before any additional billable trial; see
   [a paid run failed](troubleshooting.md#a-paid-run-failed-partly-failed-or-looks-unexpected).
6. Observe the returned run and use the Evaluation playbook. Link the
   experiment to actual run IDs, not chronological adjacency.
7. Compare quality only when the instrument and coverage support it. Compare
   token cost only when it covers equivalent end-to-end work on both sides,
   including losing branches, grading/critic work and retries where applicable.
   Unknown or partial cost excludes a final quality-cost frontier point; it
   does not erase a valid quality result.
8. Measure task-response latency on comparable executions when latency is the
   goal. A local CreatedAt clock and overall job duration include
   different work and are not an inference-latency benchmark. Token totals are
   not currency without a separately established pricing model.

After the approved follow-up, inspect its outputs and per-rubric results, not
only the new aggregate. Explain whether the targeted failure improved, what
regressed and whether the scores are comparable before recommending the next
bounded change. Keep grading fixed; a higher score under weaker criteria is
not harness improvement.

A local Pareto frontier is a nondominance calculation, not a causal improvement
line, a proof that search is better, or an acceptance decision. Running/ungraded
candidates have no invented quality coordinate.

## Use a probe to inform the training decision

A bounded inference-strategy comparison can help assess whether better outputs are
discoverable before proposing weight training. It is an optional diagnostic
route, not a mandatory hurdle for every user or every training request.

| Result | Next recommendation |
| --- | --- |
| Comparable quality lift with understood configuration | Discuss whether usable training data and the desired quality/cost trade-off justify a bounded training hypothesis |
| No lift, and the task meets the agreed requirements | Retain the satisfactory configuration; uplift is not required |
| No lift while the task still fails, or inconsistent grades | Diagnose the observed output, execution and grading before proposing a change; no lift alone does not identify the failure |
| Lift with incomplete cost or unknown runtime scope | Preserve the qualified quality observation; do not claim training ROI or a complete quality-cost frontier |
| The inference strategy already meets the goal at acceptable observed cost | Discuss retaining that configuration rather than escalating automatically |

Neither positive nor absent search lift is a calibrated predictor of fine-tuning
benefit. Training may not reproduce the search behavior or its gain. Describe
this as a heuristic and follow [Model tuning](model-tuning.md) only when its
separate data, method and approval prerequisites hold.

If the aim is to retain the chosen strategy's quality with less inference work, propose testing
that hypothesis rather than promising it: compare the original model with
Simple, the original model with the chosen strategy, and the actual tuned output with Simple
on the same appropriate benchmark. The model-tuning playbook separates the
weight effect from the serving-configuration trade-off.

**Return:** requested and observed configurations, quality/cost eligibility,
supported differences with attribution, and one recommended next decision. Do
not submit another experiment from that recommendation alone.
