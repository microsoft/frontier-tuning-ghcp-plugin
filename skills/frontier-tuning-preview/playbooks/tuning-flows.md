# Quick, Light and Deep tuning flows

**Outcome:** one finished flow with its observed result, the one recommended
next step, and honest limits on every comparison used to justify it.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | A saved skill (its instructions) in a verified ALE and a real request the person cares about |
| Evidence | The actual output of the flow's run; a score only where an evaluation actually produced one |
| Next decision | One recommended change, or retaining what already works |
| Exit | What changed, what it was measured against, and what the measurement does not establish |

Skills are instructions, rubrics are quality checks, and sample prompts —
**samples** after the first mention — are realistic requests with their
required inputs. Evaluations run and assess samples.

## Choose one flow

| Recipe | Required inputs | Core action | Optional measurement | What changes |
| --- | --- | --- | --- | --- |
| Quick | One skill and one agreed request; optional tools | Establish quality checks, then run optimized inference with `TreeSearch` or `BestOfN` | Add reviewed samples and compare against `Simple` | Selected quality checks when needed; instructions and model unchanged |
| Light | Skill, quality checks and reviewed development sample prompts | Refine the instructions, harden the checks against owner policy, then rerun the agreed optimized strategy | Remeasure `Simple` under the same revised checks | Selected instruction and check changes, verified before reevaluation |
| Deep | Suitable training samples and stable skill/checks, whether already available or prepared through Light | Fine-tune, resolve the actual output model and run the agreed matched comparison | Base `Simple`, tuned `Simple`, tuned `TreeSearch` | A fine-tuned output model, only when the provider actually returns one |

Start where the person's inputs already are. A new user can finish at Quick and
stop: that is a valid place to stop, not a stage. Whether the result is
satisfactory in real work is the person's judgment; a rubric grade alone is not
a verified or complete outcome.
`TreeSearch` is the strategy name for MCTS; qualify the actual implementation rather
than promising textbook MCTS behavior. See
[Simple, BestOfN and TreeSearch](harness-tuning.md) for the strategy contract
and [model fine-tuning](model-tuning.md) for the training prerequisites.

A standalone `Simple` trial, an instruction-only edit, or direct fine-tuning is
also a valid supported choice. These alternatives do not require completing
Quick or Light first. Do not add generation, change grading or increase spend
merely because a recipe mentions that feature.

## Bind the client, target and cases

Use the installed CLI's supported public connection and the
[CLI command contract](../references/cli.md).
The calls below are templates: replace IDs and content with exact observed
values and the person's agreed request. Use explicit `-e` for ALE operations
and a task-local `-c` for creation.
Installation, sign-in, terms and persistent configuration happen only with the
person's approval, through [setup](setup.md).

Every ALE call names its exact `workspaceId`. Choose explicit development/calibration
sample IDs before refinement and keep final validation samples out of every
earlier skill/rubric refinement and training step. An Evaluation role or a
`limit` does not prove holdout isolation. Reuse saved samples instead of adding
duplicates; never silently expand the selected cases.
The sample pairs in these examples are illustrative, not a minimum or a quota;
substitute exactly the agreed case IDs.

Use the native CLI calls below through ordinary host shell tools.

### Save many samples in one upload

For more than a few reviewed prompts of one skill and one role, upload them in
one call rather than one `samples create` each:

```
frontier-tuning -o json -e "<ale-id>" samples upload "<approved-samples.jsonl>" --skill-id "<skill-id>" --type Training
```

Use one call per skill and explicit `--type Training` or `--type Evaluation`.
Write each approved prompt as a JSONL `{"Prompt":"..."}` row.
The CLI submits rows individually and reports known failures separately from
unknown outcomes. Read `samples list` and exact `samples get` results to bind
saved IDs to full prompts and roles. Reconcile partial or unknown outcomes
before another upload.

## Quick: quality checks plus optimized inference

**No dataset is required.** Preserve exact owner-supplied checks. When new
checks are part of the agreed Quick flow, generate them from the saved
instructions, review the selection, save it, then run one agreed request through
an optimized strategy. Quick is quality checks plus optimized inference, not a
required preliminary `Simple` run.

Read the current saved skill and checks. When generation is agreed, run
`rubrics generate --skill-id "<skill-id>" --yes` with explicit `-e`, then
read back `rubrics list --skill-id "<skill-id>"`.
Generation can change stored criteria and incurs service work. Review actual
check content and enabled states. Keep a partial or unknown result unresolved
until read-back establishes what happened; another generation needs agreement.

Then run the agreed request with `TreeSearch` or `BestOfN`. A run uses
real permissions and can cause real business effects; it does not inherit
evaluation virtualization. Select the agreed strategy rather than running both:

Put the exact `TrainingModels.Id` from `models list` in the run's `models`;
`Name` is not the runtime argument; see
[runtime model identity](../references/cli.md).

```
frontier-tuning -o json -e "<ale-id>" run --query "<agreed-request>" --model "<runtime-provider-model-id>" --strategy "TreeSearch" --wait
```

Keep a multi-line request, such as a bullet list, exactly as agreed in `query`
so the trial has the samples' shape; do not flatten it.

For requested `BestOfN`, use `--strategy BestOfN --best-of-n <agreed-candidates>`
instead.

When a run starts, read its returned execution with `executions get`
(`executionId`, `skillId`). A run's answer has
no evaluation score unless one was actually returned. Inspect effective strategy
and grader behavior; requesting search does not prove that search executed.
Report the strategy as requested versus provider-reported — for example
"strategy requested TreeSearch; provider-reported: not reported" when the
returned `strategyType` is null or absent.

Read the returned execution with `executions get "<execution-id>"` and show
the request, answer, tool outcomes and returned grades in chat. Keep a pending
user-action request visible. A waited run with `-o json` never prompts. It
stops with `approvalRequired: true` and the `pendingTools`, and
exits 0. Show the pending tools and get the person's answer. Save it as one
JSON object, `{"status":"Approved","approvalScope":"Execution"}` or
`{"status":"Rejected"}`, send it once with
`executions update "<execution-id>" --file "<approval-json>"`, then read
`executions get` again. Approval runs the pending tools with their real
effects. Report any other pending request as a capability gap.

**If the trial failed, partly failed or looks unexpected** — including a
`Completed` result whose child skill failed — stop submitting. Diagnose from
that execution's exact reads and effective setup, then ask before any further
billable trial, one at a time. See
[a paid run failed](troubleshooting.md#a-paid-run-failed-partly-failed-or-looks-unexpected).

### If DirectSkill is not enabled (ER56022)

The current public CLI runtime uses workspace orchestration. For a requested
exact-skill runtime route, explain that routing constraint and agree the next
action: a scoped evaluation, an orchestrated trial, or waiting for service
support. Preserve the requested business-effect boundary and inspect the
skill actually executed. A different route or another paid trial needs the
person's agreement.

### Optional: samples and a Simple comparison

Adding samples and a `Simple` comparison is an **optional measurement branch**,
not a requirement of Quick. Save the reviewed sample prompts if needed; for
more than a few, use [one upload](#save-many-samples-in-one-upload).
Start each arm with `evaluate start`, passing exact `TrainingModels.Id`s in
`baseModels`; see
[evaluation model identity](../references/cli.md).

```
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<evaluation-model-id>" --sample-id "<development-sample-a>" --sample-id "<development-sample-b>" --strategy "Simple"
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<evaluation-model-id>" --sample-id "<development-sample-a>" --sample-id "<development-sample-b>" --strategy "TreeSearch"
```

These are two separate evaluations, not an automatic follow-up to a native
trial. Keep the agreed job count and do not reuse their development cases as
an untouched final holdout. Sample generation is another provider job, not a
prerequisite: generate only when wanted, then curate its candidates before
upload. Keep every sample a natural task request, with reusable procedure in
instructions, facts in context/tools and judgments in quality checks.
For an agreed BestOfN arm, set `strategy: "BestOfN"` with its positive
requested `bestOfN`; do not add `bestOfN` to Simple/TreeSearch.
Read each actual returned evaluation ID with `evaluate status` and `evaluate results`,
reporting elapsed time as in [While a run is in progress](#while-a-run-is-in-progress).
Show the actual per-sample answers and grader reasoning in chat.

## Light: reviewed samples, refined instructions, harder checks

Light uses reviewed sample prompts as evidence to improve instructions and
quality checks around the model. Select actual development/calibration cases,
not final validation cases or a default whole-skill collection:

Keep exact saved roles ([refinement contract](../references/cli.md)).
Current CLI refinement consumes approved Training cases; retain separate
Evaluation cases for the comparison.

```
frontier-tuning -o json -e "<ale-id>" skills refine start --skill-id "<skill-id>" --mode instruction --sample-id "<development-sample-a>" --sample-id "<development-sample-b>"
frontier-tuning -o json -e "<ale-id>" skills refine detail "<skill-refinement-id>"
frontier-tuning -o json -e "<ale-id>" skills refine apply "<skill-refinement-id>" --skill-id "<skill-id>" --yes
frontier-tuning -o json -e "<ale-id>" skills refine start --skill-id "<skill-id>" --mode rubrics --sample-id "<development-sample-a>" --sample-id "<development-sample-b>"
frontier-tuning -o json -e "<ale-id>" skills refine detail "<rubric-refinement-id>"
frontier-tuning -o json -e "<ale-id>" skills refine apply "<rubric-refinement-id>" --skill-id "<skill-id>" --yes
```

These are staged calls, not a batch: wait for each actual proposal,
review its selected changes, apply and read back before the next step.
Report time spent waiting as in [While a run is in progress](#while-a-run-is-in-progress).
The run's submission mode determines its complete application. Inspect the
proposal before applying and verify prompt, rubrics, name and knowledge
afterwards. Current public samples reference one skill; read the skill's
checks and actual graded snapshots when establishing the measurement.

Harder checks must reflect owner policy, not merely force a higher score.
Changing them changes the instrument: remeasure the reference and candidate
under that instrument, then rerun the agreed optimized strategy. An explicit
instruction-only request preserves grading instead of silently becoming Light.
A proposal, application acknowledgement or internal refinement score is not
measured agent improvement.

For a measured version of Light's instruction step, a
[hill climb](../references/hill-climbing.md) makes one root-cause change per
round from development failures, and keeps it only when its agreed target
beats the baseline noise on the development samples and rises on the held-out
samples while its held checks hold. A confirmation re-run then decides whether
the best version is adopted. The climb is one option within Light, not a
required stage; the staged calls above remain valid on their own.

## Deep: fine-tuning with a matched comparison

Deep adds fine-tuning and a matched comparison to stable skill/checks.
Those resources may come from Light or already exist; Light is not a prerequisite.
Keep final validation samples out of every earlier refinement and training step.

Before proposing Deep, run the
[headroom check](model-tuning.md#test-the-quality-token-and-latency-hypothesis).

`tune start` is whole-ALE scope, not a sample-subset adapter.
Inspect the actual eligible Training sample IDs and ensure they match the agreed
training scope, with no reserved validation cases. If they do not, establish a
supported isolation path with its actual impact before training; do not silently
move, relabel or delete samples. A local note is not an isolated training snapshot.
After submission, read `tune diagnostics "<job-id>" --include-verbose-logs`
to report the Training-stage log counts (`Input examples received`, prepared,
used for training and used for validation). Do not treat diagnostics
`scope.trainingSampleCount` as the training set; it is a workspace-snapshot
scope field and can include Evaluation samples. If `Input examples received`
matches the current Training-sample count, Evaluation samples appear excluded by
count evidence only. The logs list no sample IDs, so pre-existing Evaluation
samples are not proven held-out; keep the benchmark on fresh post-submission
samples when independence matters.

Count `SampleType: Training` rows from `samples list`.
The service requires at least 11 for fine-tuning; with fewer, help prepare
suitable examples before submitting ([sample minimum](model-tuning.md#training-sample-minimum)).
Before Deep's training and evaluations, follow
[the connector check and directory-data warning](model-tuning.md#the-me-connector-and-training-tools).
Warn when `Me` is enabled; obtain agreement before a supported connector change.
An enabled `Me` alone does not block training. On a tool-setup failure, use
that same procedure before proposing another paid attempt.

```
frontier-tuning -o json -e "<ale-id>" tune start --base-model "<training-base-model-id>" --new-model "<new-model-name>" --epochs "<agreed-epochs>"
```

For `baseModel`, select `FTBaseModels[].Id`, not
`TrainingModels[].Id` or `EvaluationModels[].Id`;
see [fine-tuning identity](../references/cli.md).
The fine-tuning base-model ID and the evaluation model ID are different
identifiers; resolve them from the catalogue. `evaluate start --base-model`
resolves the selected catalogue model to its submitted ID
([fine-tuned model identity](model-tuning.md#fine-tuned-model-identity)).
`epochs` accepts 1-10; no universal count follows from Deep.

Read the exact tuning job and its provider-linked output. While it stays
`Running`, also read `tune diagnostics "<job-id>" --include-verbose-logs`
and report failed attempts as described in
[Model tuning](model-tuning.md#keep-post-training-stages-distinct), not as healthy progress.
The model is available for evaluation once `tune status` reports `Succeeded`
with its `ModelDeployment` stage `Succeeded`. Find it in `models list` as the
one `IsFineTuned` row whose `DisplayName` equals the job's `NewModelName`
exactly; report that as a name match, not a job-ID link. Then
carry the agreed comparison forward without another
approval merely because its actual identifier is now known.

Start the three agreed arms with the base row's ID, the tuned row's `Id` (its
checkpoint `Name` is refused with HTTP 400 `ER07011`) and the same reserved
validation IDs:

```
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<base-evaluation-model-id>" --sample-id "<validation-sample-a>" --sample-id "<validation-sample-b>" --strategy "Simple"
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<tuned-model-row-id>" --sample-id "<validation-sample-a>" --sample-id "<validation-sample-b>" --strategy "Simple"
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<tuned-model-row-id>" --sample-id "<validation-sample-a>" --sample-id "<validation-sample-b>" --strategy "TreeSearch"
```

Keep the same held-out sample IDs, skill, applied checks and relevant inputs
across the arms. The first pair examines the model change; the last pair examines
search on the tuned model, only as far as historical configuration and coverage
support those interpretations. Reporting only the last arm cannot separate them.

This is an agreed three-arm recipe, not permission to add jobs to a different
training request. Retain individual results if one arm is unavailable.

To put the tuned model to work, it needs to be enabled for the ALE's inference
choices: a deployed agent can't name one. Offer that after the comparison, as
[the model step](../references/cli.md#adopt-and-use)
describes; keeping the base model is also a valid outcome.

## While a run is in progress

Read the exact run's status with the matching CLI status command and report what it returned.
Elapsed time is **derived**: the current time converted to UTC minus the start.

| Status read | Start field |
| --- | --- |
| `evaluate status`, `tune status` | `CreatedAt` |
| `skills refine status`, `rubrics refine status` | `CreatedDateTime` |

These are UTC strings with a `+00:00`
offset, such as `2026-09-28T09:04:43.3190000+00:00`. An exact submission receipt time can also
serve as the start.
`UpdatedAt`, `LastUpdatedDate` and `LastModifiedDateTime` are record updates,
not a start or progress.

- Read a fresh current time rather than reusing the injected `current_datetime`,
  which is from the turn's start and can carry a local offset. Parse both times
  as offset-aware instants and subtract them; never compare wall-clock digits.
  Some JSON parsers turn these strings into local-time values, so keep the
  offset through the subtraction. In whichever shell is in use, for example:
  PowerShell
  `([DateTimeOffset]::UtcNow - [DateTimeOffset]$job.CreatedAt).TotalMinutes`
  (or `$job.CreatedDateTime`; `ConvertFrom-Json` yields local values), or a
  POSIX shell's `date -u +%Y-%m-%dT%H:%M:%SZ` for the current UTC time.
- `initial_wait`, delays, sleeps and timeouts are upper bounds on how long a
  call may block, and calls often return in seconds. Never add them up as
  elapsed time.
- Name the start field beside the value. If the current time is
  `2026-09-28T11:19:03+02:00` and `CreatedDateTime` is `2026-09-28T09:04:43.3190000+00:00`,
  report about 14 minutes since `CreatedDateTime` (derived), not two hours.
  `CreatedAt` can move forward on resubmission, so it is the latest record
  creation unless an earlier receipt or observation is known.
- If the start or current time is unknown, say elapsed time is unknown instead
  of estimating one. Elapsed time is not progress, execution duration or an ETA.
- A tuning retry time is the latest `StepRetryScheduled` diagnostics entry's
  time with its verbatim message; never compute one from its prose. A Running
  status can hide failed attempts; see
  [Keep post-training stages distinct](model-tuning.md#keep-post-training-stages-distinct).

## Compare only what the evidence supports

**Scores from different flows are not a before/after.** If Light changes the
checks, its score is not directly comparable with Quick's earlier score.
Stricter checks establish neither improvement nor that the agent was "not worse."
Establish a fresh comparison baseline under the revised instrument.

Being in the same flow does not establish causal comparability either, and
search may consume more model work; follow the
[comparison gates](../references/evidence.md). No uplift,
token saving or latency benefit is promised by choosing a recipe. Where the
evidence cannot support a claim, keep the individual scores and say what is
missing.

## What a result does and does not establish

Report only what was read ([claims index](../references/evidence.md)).

- A grade measures the checks, not real-world business completion, and a
  simulated or virtualized evaluation write is not live persistence. Never
  call a result "verified" or a "complete outcome" from a grade alone; say it
  is rubric-graded, and simulated where the evaluation was virtualized.
- Report each provider `Score` as returned beside its declared `ScoringScale`
  (a percentage only when that row declares 0–1); never rescale it or write it as "x / Max" ([why](evaluation.md#inspect-the-result)).
- A failed, partial or unexpected paid run in any flow is diagnosed before
  anything new is submitted; ask before each additional billable trial
  ([a paid run failed](troubleshooting.md#a-paid-run-failed-partly-failed-or-looks-unexpected)).

**Return:** the flow that ran, its observed output and any actual scores, the
comparison's limits, and one recommended next action — including retaining the
current configuration when it already meets the goal.
