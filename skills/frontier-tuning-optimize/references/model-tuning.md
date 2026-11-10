# Model fine-tuning and actual output-model comparisons

**Outcome:** the agreed fine-tuning job and, when supported, evaluation of the
actual returned model or checkpoint against the original.

Respect the person's supplied settings rather than restarting a beginner
walkthrough. Recommend training from actual output and execution evidence, not
anticipated shortcomings or a wish for an uplift chart; a prior
[inference probe](inference.md#use-a-probe-to-inform-the-training-decision)
can support the hypothesis but replaces none of these prerequisites. Read
[the evidence contract](../../shared/evidence.md).

An agreed train-and-evaluate task can resolve its output model ID after
training without another approval for that identifier.

1. Base a training recommendation on actual evaluation evidence and suitable
   data; an explicit supported unmeasured experiment is a valid separate
   request, not an improvement claim. Training doesn't fix a missing tool
   handler or absent grades.
2. Review training-data suitability: underlying cases, rubric coverage, policy
   consistency and source permissions. Paraphrases are not independent
   held-out cases, and sample labels give no data-count threshold, enforced
   holdout or optimizer isolation. Keep final validation samples out of every
   earlier refinement and training step; exposed cases are development or
   calibration evidence. `tune start` uses whole-ALE training scope, so verify
   that the actual eligible Training IDs match the agreed set, using a supported
   isolation path if needed, without silently moving, relabelling or deleting
   unrelated samples.
3. Read the [model catalogue](../../shared/cli.md) and bind exact model IDs;
   configuration readiness is not provider schedulability.
4. Specify the base model, output name, data scope, requested epochs
   (1-10), evaluation configuration and known resource implications, and record
   them as [epoch settings](#choose-and-learn-from-an-epoch-setting) describe.
5. Check the [sample minimum](#training-sample-minimum) and
   [Me connector](#the-me-connector-and-training-tools), then send the agreed
   `tune start` under normal permissions. Keep intent and outcome records
   quietly; never replay an operation whose effect is unknown.
6. Follow progress as timed observations. A resubmission can move Created, so
   keep the original or a labelled earliest-observed time for
   [elapsed time](../../shared/evidence.md#elapsed-time). Read failed and retried
   attempts behind Running as [post-training stages](#keep-post-training-stages-distinct)
   describe. Null scores or a completed wrapper don't establish useful output.
7. Resolve the output model under [fine-tuned model identity](#fine-tuned-model-identity)
   and show how it links to the job before comparing it. Evaluate it on the
   unchanged rubrics, grader and harness to isolate the weights, and keep training
   spend separate from evaluation and inference work.
8. Discuss comparison eligibility, regressions and explicit
   [adoption](optimization.md#keep-restore-or-review).

## Method, data and route prerequisites

SFT, DPO and RFT use different input and grading contracts; RFT may require a
grader, tools and a response format. Verify the method against the
[CLI contract](../../shared/cli.md); if `tune start` can't express a required
method or setting, report that gap rather than inventing a parameter or
dropping the request.

Review the actual materialized training and validation groups, not just
sample labels, and record requested versus actual counts. An empty training
set is a blocker; a percentage overshoot needs review. Grouping does not
establish semantic holdout independence.

Before training approval, confirm that the baseline and the actual output both
have a supported, scoped evaluation route under the intended rubrics and grader;
prompts kept only in local files are not provider samples until saved. If the
returned model can't be evaluated on that benchmark, report the gap before
training, then stop or get explicit agreement to development-only evidence
without a generalization claim. Do not substitute exposed calibration cases.

## Choose and learn from an epoch setting

Setting the requested count differs from finding a useful one. There is no
established best epoch value or dataset-size formula, and no 50-sample
requirement or three-epoch default.

1. Reuse a source-backed recommendation or agreed prior setting; otherwise
   label a bounded pilot value as a hypothesis with its rationale, or ask one
   consequential question.
2. Set an explicit value; when omitted, the server default applies and no
   read path shows it.
3. Hold other variables fixed and evaluate the actual output on the unchanged
   independent benchmark; better training or calibration grades alone do not
   establish generalization.
4. Recommend retaining, stopping, diagnosing or one further approved epoch
   experiment. No automatic sweep, invented early stopping, checkpoint
   selection or assumed monotonic improvement.

Nothing saves the training configuration: `tune list` and `tune status` do not
supply epochs, even after the job finishes. Record the requested settings at
submission in the conversation or a task-local working record, unless the
person prefers not to store them; don't ask another storage question. Never
claim to recover an unrecorded epoch value in another session.

Show a short plan (base model, output name, approved
Training examples, settings, follow-up evaluation) and keep it with the
acceptance and job ID.

## The Me connector and training tools

Check `Me` first when training setup reports `TOOL_SETUP_FAILED`,
`TrainingToolsUnavailable` or no training tools, then the Environment's other
connectors. An enabled connector is a lead, not an established cause, and
doesn't justify holding back `tune start`.

Read `Me` from the `Tools` row whose `Name` or `Type` is `Me` in the exact
ALE's `environments get`; `tools discover` omits it even when enabled. If the
read fails, say `Me` was not checked, never that it is disabled. Other enabled
default or legacy connectors (such as Teams or Email) are unverified and may
affect training tools; claim no cause either way.

Disabling `Me` is optional; offer it after such a failure or when asked.
Change any connector only after the person agrees, once, through a supported
operation using its observed ID, then read the export back and confirm the
state, such as `Enabled: false`. An unavailable control is a capability gap,
not a reason to switch transports.

**Directory data in evaluation transcripts.** When `Me` is enabled before Deep,
or before evaluating or chatting with any model, say once: "Me is enabled. Base
and fine-tuned models, with Simple or TreeSearch, have been observed calling
people tools that return real directory data for the signed-in user into
evaluation transcripts. If your evaluation data must stay synthetic, consider
disabling Me for this ALE where a supported control is available."
Keep `Me` unchanged unless the person chooses to disable it. Report tool calls
as [directory data](../../shared/directory-data.md) says.

## Training sample minimum

The service's `MinimumRequiredSamplesForSampleBasedFineTuning` requires at
least 11 Training samples; neither the CLI nor its help states it, and the
service may reject `tune start` below it. Count `SampleType: Training` rows
from `samples list` (`environments get` lists `Samples: []` even when samples
exist). With fewer than 11 eligible Training samples, explain the missing
examples and help prepare suitable data before submitting training. The
minimum is not a quality threshold; meeting it does not establish suitability
or permission to include unrelated examples.

## Keep post-training stages distinct

Read `tune status "<job-id>"` and show the observed state, monitoring only
within the agreed cadence and stopping conditions; call no retired evidence or
composition helpers. After submission, read
`tune diagnostics "<job-id>" --include-verbose-logs` for the Training-stage
counts below. One diagnostics read is an observation, not a watch or quality
verdict; `jobs.diagnostics` doesn't replace it.

Keep the job's terminal state, returned `fine_tuned_model`, checkpoint metrics
and metadata, and the later benchmark as separate evidence. A succeeded job
does not prove checkpoint metrics are readable or the desired checkpoint was
selected; checkpoint history and epoch records are unavailable. Quote
diagnostics `Model versions available` and `Grader ... selected` lines
verbatim, or say "selection metric not reported"; the last step is not
necessarily selected. Don't relabel a mixed model set's aggregate as a
checkpoint score.

**Readings to report as observed:**

- An early diagnostics 404 does not prove the job is missing; read later.
- `tune status` can report `Cancelled` minutes before diagnostics stop
  reporting `Running` or `InProgress`; report both with read times.
- Training-stage log lines (`Input examples received`, `Examples used for
  training`, `Examples used for validation`, `Training data is ready`) are the
  reported training data. Quote `scope.trainingSampleCount` and
  `scope.validationSampleCount` only as "workspace snapshot scope (not the
  training set)". `WorkspaceSnapshotMetadata.ToolsCount` is not the training
  tool count; use the "Tools enabled for training" log entry.
- When `Input examples received` matches the ALE's Training-sample count, say
  "Evaluation samples appear excluded by count evidence"; otherwise warn that
  the input scope needs investigation. The logs list no sample IDs, so
  pre-existing Evaluation samples are **not proven held-out**; prefer fresh
  post-submission samples for the benchmark.
- `isProgressStale` and `lastProgressDateTime` describe reported progress; a
  quiet period is not a stalled or failed job. Say when the step count is
  unavailable.

**Failed attempts behind a Running status.** Top-level `Running` is not healthy
progress when diagnostics report failures. Before calling a long-running job
healthy, report with the read time and "top-level status still Running":

- `stages[].failedAttempts` beside the logged `StepFailed` count, overall and
  per stage, including any disagreement;
- a stage `Succeeded` after logged failures, or still listing errors such as
  `ModelDeploymentFailed` "Job execution failed with an unknown error.", as
  "earlier attempts failed; final attempt succeeded" ("an earlier attempt
  failed" for one), not a current failure;
- the latest Error-level entry's `code`, `category`, `stage`, `retryable` and
  `observedDateTime`, and any `retryable: false` entry as its own warning;
- `<CODE>_DETAILS` and `<CODE>_EXCEPTION_DETAILS` verbatim beside their code;
  they explain it and are not extra failures. Quote a long traceback's
  relevant lines. Without `--include-verbose-logs` they are unread, so never
  report "no details";
- each `StepRetryScheduled` entry's stage, time and verbatim message,
  including Deployment retries. The latest entry's time is the tuning retry
  time; never compute one from its prose. Say when a later `StepStarted`,
  `StepFailed` or `WorkflowCancelled` followed it.

A non-retryable code with repeated attempts is a clear warning, not a verdict
or cause. Offer inspection or cancellation as the person's choice; do not
cancel, retry or resubmit unless they ask. Absent fields are unknown, not zero;
a terminal status keeps its failed-attempt history.

### Fine-tuned model identity

Read the trained model's `IsFineTuned: true` row in `models list`
`TrainingModels` or `models list --fine-tuned`: an `Id` (a GUID), a raw
checkpoint `Name` and a `DisplayName`.

- **Identifier.** Pass the row's `Id` to `evaluate start --base-model` and
  `run --model`, as the [CLI contract](../../shared/cli.md#common-operations)
  gives. When you offer an evaluation against base before enabling it, name
  that `Id`, not the `Name`, as the model it would run.
- **Lineage.** [`models list`](../../shared/cli.md#publication-and-model-selection)
  links no row to its job or checkpoint, and a later appearance or a similar name is not lineage. Link it only when exactly one fine-tuned row's
  `DisplayName` equals the job's `NewModelName`, and call it "matched by
  DisplayName = NewModelName (a name match; no job-ID link)". Several or no
  exact matches mean lineage is unresolved: do not pick one by chronology or
  checkpoint name, select an arbitrary new row or claim the job produced no
  model. Treat a failed read as unread. A row can appear before deployment
  finishes with the raw checkpoint name as its `DisplayName`: say "not renamed
  yet; wait for `ModelDeployment` Succeeded", not "no match".
- **When to offer it.** Only after `tune status` reports the job and its
  `ModelDeployment` stage `Succeeded`; before that, it is not yet available
  for evaluation or chat.
- **Output model versus enabled execution model.** The row is the job's
  [output model](../../shared/domain-model.md#models-and-publication);
  neither the job nor the row enables it as an execution model. Evaluations
  and runs can name its `Id` and change nothing. Enabling it is the person's
  separate decision;
  [Deploy's status questions](../../frontier-tuning-deploy/references/deploy.md#status-questions)
  say what it would change and how to report it, and
  [Deploy's model selection](../../frontier-tuning-deploy/references/deploy.md#1-confirm-the-target)
  makes the change.

External deployment, inference or cleanup stages report their own outcome;
they are not product publication, and this guidance doesn't authorize them or
deployment creation and checkpoint selection. Removing a deployed model is the
person's choice, not a step Optimize takes on its own; the
[`models delete` row](../../shared/cli.md#publication-and-model-selection) says
what the CLI offers. To check a removal, read `models list --fine-tuned` once. A listed row
hasn't been removed; `Deleted` is an acknowledgement, and `NotFound` or a
missing row doesn't show when or whether serving and billing stopped.

## Test the quality, token and latency hypothesis

Check headroom first. When
[noise band and headroom](../../shared/evidence.md#noise-band-and-headroom)
adds its ceiling note for the base model on the comparison samples, tell the person "Little headroom: a tuned
improvement may not be measurable at this sample size; consider harder samples
or a resource-use-at-parity goal." The note is informational, and Deep remains their choice.

Explain why training might help this failure or serving goal. If a stronger
inference strategy found better answers, training may recover some of that
quality with less inference work; that is not a promised saving or a reason to
skip skill improvements, sound grading or data review.

| Configuration | What the comparison can help answer |
| --- | --- |
| Original model with Simple | The baseline for ordinary inference |
| Original model with the approved inference strategy | Whether extra inference exploration improves the result under the same grading |
| Actual tuned output with Simple | Against the first row, the weight-change effect; against the second, the serving-configuration trade-off |

Hold cases and applied criteria fixed. Count whole inference work, including
nonwinning branches, grading and retries, not only the selected answer's
tokens. Measure task-response latency apart from queue time and run duration,
and keep training cost separate. Missing coverage means the saving is not
established, even when the quality comparison is usable. Each row answers a
different question; run only the comparisons the person's question needs, and
ask only about new scope or spend.

**Return:** the supported result or blocker and one next recommendation for
the user's goal. Production publication is out of scope. Another training job
needs an exact authorized fixed step or a new decision; there is no autonomous
escalation.

## Deep: fine-tuning with a matched comparison

Deep adds fine-tuning and a matched comparison to a stable skill and checks;
Light is not a prerequisite. Before proposing it, run the
[headroom check](#test-the-quality-token-and-latency-hypothesis) and confirm
the training scope, [sample minimum](#training-sample-minimum) and
[Me connector](#the-me-connector-and-training-tools), also before another paid
attempt after a tool-setup failure.

```
frontier-tuning -o json -e "<ale-id>" tune start --base-model "<training-base-model-id>" --new-model "<new-model-name>" --epochs "<agreed-epochs>"
```

For `tune start --base-model`, select `FTBaseModels[].Id` (JSON
`ftBaseModels`), not `TrainingModels[].Id`
([fine-tuning identity](../../shared/cli.md)); resolve the evaluation model
IDs separately.

Report failed attempts while `Running` as
[post-training stages](#keep-post-training-stages-distinct) describe. Once the
[tuned row](#fine-tuned-model-identity) is available, plan a fair comparison:

- Keep the skill, applied checks, reserved validation cases
  ([choose the cases](optimization.md#choose-the-cases)) and other inputs
  the same across arms, varying only the model or, for an inference
  question, the strategy.
- Check existing evaluations against those inputs and reuse a match as the
  arm it covers.
- Choose the arms from the hypothesis and evidence. "Is the tuned model better
  than base?" needs base and tuned under one strategy; add a strategy arm only
  when the question or hypothesis is about inference
  ([what each comparison answers](#test-the-quality-token-and-latency-hypothesis)).
- In the comparison plan, name the runs, samples and repeats. Give the ID of
  the existing evaluation you reuse, or the closest one's ID and each input
  that differs, such as cases, checks, strategy or skill version. Say the runs
  start only once the person accepts the cost. When an arm has fewer repeats
  than its baseline, or either has under 3, warn as
  [apply and evaluate](optimization.md#apply-and-evaluate-the-accepted-plan)
  says.

```
frontier-tuning -o json -e "<ale-id>" evaluate start --skill-id "<skill-id>" --base-model "<model-id>" --sample-id "<validation-sample-a>" --sample-id "<validation-sample-b>" --strategy "<strategy>"
```

Pass the tuned row's `Id` as `--base-model` for the tuned arm. Retain
individual results if one arm is unavailable.

Afterwards, offer [enabling it](#fine-tuned-model-identity); keeping the
base model is also a valid outcome.

## Training failures

Distinguish failed status or event reads, provider terminal failure, monitor
failure and unavailable checkpoint metrics. A monitor failure doesn't prove
the job stopped, and a succeeded training job can fail a later stage. Keep
each observation and the original job ID; a bounded read retry doesn't permit
repeating or cancelling training or starting another job.

Read `tune diagnostics "<job-id>" --include-verbose-logs` and report the code
with its details entries, claiming no established cause.

| Code | Meaning and next action |
| --- | --- |
| `SCORING_EXAMPLE_FAILED` | The pre-training grader returned an error while scoring a validation example. It is not a low score and says nothing about rubric quality. Treat it as likely service-side; do not rewrite rubrics, samples or instructions in response. A detail ending "(The scoring check could not be completed)" supports that reading. |
| `TOOL_SETUP_FAILED` | Training could not prepare tools. Check [Me](#the-me-connector-and-training-tools) first, and report named tools from `TOOL_SETUP_FAILED_DETAILS`. |
| `TrainingToolsUnavailable` | No training tools were found before starting. Check [Me](#the-me-connector-and-training-tools) and the other connectors; ask before any supported disabling or another training job. |

A provider can retry its own stage while the job stays Running; that is not a
new user submission. Propose one diagnostic trial at a time.
Reconcile unknown effects before another write.
