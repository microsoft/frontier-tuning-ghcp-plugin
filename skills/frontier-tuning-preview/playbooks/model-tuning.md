# Model fine-tuning and actual output-model comparisons

**Outcome:** the agreed fine-tuning job and, when supported, evaluation of the
actual returned model/checkpoint against the original.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | An evidenced weight-training hypothesis or an explicit expert request whose prerequisites must be established |
| Evidence | Baseline, actual data/splits, supported method, exact base model, requested settings and evaluation instrument |
| Next decision | Resolve a data/method gap, review one bounded training request, or inspect an already submitted job |
| Exit | Separate job/output/benchmark observations and one recommendation; no inferred selection, adoption or next training job |

Respect supplied settings rather than restart a beginner walkthrough. Explain
unsupported intent instead of dropping it. A prior
[inference probe](harness-tuning.md#use-a-probe-to-inform-the-training-decision)
may support the hypothesis, but neither guarantees training benefit nor replaces
these prerequisites.

Read [the evidence contract](../references/evidence.md).

Recommend training from actual output and execution evidence, not anticipated
shortcomings or a desire to produce an uplift chart.

An agreed train-and-evaluate task can resolve its
actual output model ID after training without another approval solely for that
identifier; other decisions follow
[keep approvals separate](../references/cli.md#approval-and-recovery).

1. Base a training recommendation on actual evaluation evidence and suitable
   data. An explicit supported unmeasured experiment remains a valid separate
   request, not an improvement claim. Training does not fix a missing tool
   handler or absent grades.
2. Review training-data suitability and role separation. Inspect underlying
   cases, rubric coverage, policy consistency and source permissions.
   Paraphrases are not independent held-out cases. Do not invent a data-count
   threshold, enforced holdout or optimizer isolation from sample labels.
   Keep final validation samples out of every earlier skill/rubric refinement
   and training step, not only this training job. Previously exposed cases are
   development/calibration evidence, not an independent final holdout.
   `tune start` is whole-ALE training scope: verify the actual eligible
   Training IDs match the agreed set. A count or role label alone is not
   isolation. Use a supported isolation path if necessary, without silently
   moving, relabelling or deleting unrelated samples.
3. Read the current model catalogue and supported training path. Bind exact
   model IDs and distinguish configuration readiness from provider schedulability.
   `models list --fine-tuned` can inspect explicitly flagged trained models, but is
   only a subset of `models list`, not a producing-job link or
   selected checkpoint. See [catalogue and diagnostics capabilities](../references/cli.md).
4. Specify the base model, intended output identity, data scope, requested
   epochs, evaluation configuration and known resource implications.
   `tune start` `epochs` accepts 1-10.
5. Record requested settings at submission. `tune list` and
   `tune status` do not supply epochs; a finished job cannot supply that fact later.
   Unknown effective settings remain unknown.
6. Count Training samples against the [service minimum](#training-sample-minimum)
   and read [the Me connector](#the-me-connector-and-training-tools) as an
   informational note, then
   send the agreed `tune start` under normal host/service permissions. Keep
   intent/outcome records quietly and never replay an unknown actual effect.
7. Follow job progress as timed observations. Resubmission can move Created;
   preserve original submission or clearly labelled earliest-observed time.
   Derive elapsed time as in [While a run is in progress](tuning-flows.md#while-a-run-is-in-progress).
   Null scores or a completed wrapper do not establish useful training output.
8. Read the actual output model/checkpoint identity and its provider link to
   the job. A model appearing later or having a matching name does not prove
   lineage. If the link is absent, preserve the two observations separately.
   See [fine-tuned model identity](#fine-tuned-model-identity) for the name
   match the catalogue allows and when to offer the model.
9. Evaluate the returned model on the unchanged approved evaluation instrument
   and the same harness to isolate weights. Pass the fine-tuned row's `Id`, not
   its `Name`, in `evaluate start` `baseModels` and in a run's `models`. Keep training spend
   separate from evaluation/inference token work.
10. Discuss comparison eligibility, regressions and explicit
    [adoption](improve.md#3-adopt-and-use-or-loop-back).

## Method, data and route prerequisites

Establish which supported path is being proposed: SFT, DPO and RFT use different
input and grading contracts. Verify the requested method against the
[CLI contract](../references/cli.md). RFT may require a grader, tools and
response format. If `tune start` cannot express a required method or setting,
report that capability gap rather than inventing a parameter or dropping it.

Review actual materialized training/validation groups and existing assignments,
not just source sample labels. Record requested versus actual counts and a
separate benchmark. Empty training is a blocker; percentage overshoot needs
review. Grouping does not establish semantic holdout independence.
After submission, read `tune diagnostics "<job-id>" --include-verbose-logs`:
Training-stage log lines such as `Input examples received`, `Examples used for
training`, `Examples used for validation`, and `Training data is ready` are the
pipeline's reported training-data counts. Do not use diagnostics
`scope.trainingSampleCount` as the training set.

Establish benchmark accessibility before training approval: both the baseline
and actual output need a supported, scoped evaluation route under the intended
instrument. Held-out prompts kept only in local files are not provider samples
and cannot be evaluated until they are saved. Stop if the required
test cannot be run, or agree explicitly to development-only evidence without
a generalization claim; do not substitute exposed calibration cases.

## Choose and learn from an epoch setting

Distinguish "set the requested count" from "find a useful count". No universal
best epoch value or dataset-size formula is established by this integration.
The example using two epochs is an illustration, not a default policy.
Neither Deep nor any other recipe imposes a universal 50-sample requirement
or three-epoch default.

1. Reuse an applicable, source-backed recommendation or an explicitly agreed
   prior setting when available. Otherwise label a bounded pilot setting as a
   hypothesis and explain its rationale; ask one consequential question if the
   choice cannot be made responsibly from the known context.
2. Set an explicit supported value for an epoch experiment. Record it with the
   base model, actual training set, evaluation instrument and known resource
   implications before approval/submission. Omitting it means a server default
   whose value is not established by the reviewed read paths.
3. Hold other relevant variables fixed. Evaluate the actual output on the
   unchanged independent benchmark; better training/calibration grades alone
   do not establish generalization.
4. After reviewing the result, recommend retain, stop, diagnose, or one further
   approved epoch experiment. No automatic sweep, invented early stopping,
   checkpoint selection or monotonic improvement assumption.

The `tune start` call carries the requested settings, and nothing persists a
training-configuration receipt. Keep them in the conversation or a
task-local working record, respecting explicit no-storage preferences; do not
ask another storage question or claim cross-session recovery of an
epoch value that was never recorded. Status/list reads still do not establish
the effective count.

Before cost acceptance, show a short training plan: base model, output name,
approved Training examples, requested settings and the follow-up evaluation.
Keep it with the selected acceptance and job ID. After training, show the
actual output identity and how it was linked to the job before comparing it.
Follow the shared [cost gate](../references/conversation.md#cost-acceptance);
an instruction-edit approval is not permission for model training.

## The Me connector and training tools

Check `Me` first when training setup reports TOOL_SETUP_FAILED or no training
tools. An enabled connector alone does not establish a failure or justify
holding back `tune start`.

To read `Me`, find the `Tools` row whose `Name` or `Type` is `Me` in the exact
ALE's `environments get` read. `tools discover` omits `Me` even when it is
enabled, so it cannot answer this. If the read fails, say `Me` was not checked;
never report it as disabled. Any other enabled default or legacy connector (a
built-in row such as Teams or Email) is not verified; it may affect training
tools. Do not claim it causes or avoids a failure.

Disabling `Me` is optional. Offer it when setup has failed as above, or when the
person asks. Never disable it without their agreement. After they agree,
disable it once, read the export again and confirm `Enabled: false`.

**Directory data in evaluation transcripts.** When `Me` is enabled before Deep,
or before evaluating or chatting with any model, say once: "Me is enabled. Base
and fine-tuned models, with Simple or TreeSearch, have been observed calling
people tools that return real directory data for the signed-in user into
evaluation transcripts. If your evaluation data must stay synthetic, consider
disabling Me for this ALE where a supported control is available."
Any model or strategy can make these calls. Keep `Me` unchanged unless the
person chooses to disable it. Report tool names and call counts only, never
the returned personal data.

Read available connector state through the current CLI. Change a connector
only through a supported operation after agreement, using its observed ID,
then verify the state. An unavailable built-in control remains a capability
gap rather than a reason to switch transports.

## Training sample minimum

The service's sample-based fine-tuning configuration
(`MinimumRequiredSamplesForSampleBasedFineTuning`) requires at least 11
Training samples; neither the CLI nor its help states it. With fewer,
`tune start` may be rejected. Count `SampleType: Training` rows from
`samples list` (the `environments get` read lists `Samples: []` even when
samples exist). With fewer than 11 eligible Training samples, explain the
missing examples and help prepare suitable data before submitting training.
This service minimum is not a quality threshold; meeting it does not establish
training suitability or permission to include unrelated examples.

## Keep post-training stages distinct

Read `tune status "<job-id>"` for the identified job and show its observed
state in chat. Monitor only within the agreed cadence and stopping conditions.

Use exact-target `tune status` and `models list` reads, then
the agreed matched comparison in [Deep](tuning-flows.md#deep-fine-tuning-with-a-matched-comparison).
Do not call retired evidence/composition helpers or select an arbitrary
new catalogue row as the trained output.

If no supported provider lineage assertion is found in the catalogue window,
report the link as unresolved rather than claiming the job produced no model.
Failed reads remain unread. The evaluation link describes a reported
model set, including mixed sets; its aggregate is not relabelled as an isolated
checkpoint score. Checkpoint history and epoch records stay unavailable.
`tune diagnostics` `metrics` can report `Model versions available` and
`Grader ... selected` scores; quote those lines verbatim. Say "selection
metric not reported" when they are absent; the last step is not necessarily
the selected checkpoint.

Track the provider job ID and terminal state, returned `fine_tuned_model`,
checkpoint metrics, selected checkpoint/model metadata, and subsequent benchmark
as separate evidence. A succeeded job is not proof that checkpoint metrics are
readable or that the desired checkpoint was selected and evaluated. Requested
output names and catalogue appearance are not lineage.

### Fine-tuned model identity

Read the trained model's `IsFineTuned: true` row in `models list`
(`TrainingModels` and `EvaluationModels`) with an `Id` (a GUID), a raw
checkpoint `Name` and a `DisplayName`.

- **Identifier:** pass the row's `Id` in `evaluate start` `baseModels` (sent
  as the job's `BaseModelName`) and in a run's `models`. Its `Name` is refused
  before any job is created with
  HTTP 400 `ER07011` ("The specified base model was not found among the
  workspace's available models"). Base-model rows keep their catalogue `Name`.
  After `ER07011`, nothing was created: correct the identifier and resubmit
  once; it is not a permission or deployment problem.
- **Lineage:** no row carries the producing job ID. Link it only when exactly
  one fine-tuned row's `DisplayName` equals the job's `NewModelName` exactly,
  and call it "matched by DisplayName = NewModelName (a name match; no job-ID
  link)". Several or no exact matches mean lineage is unresolved; do not pick
  one by chronology or checkpoint name. Rows can appear before deployment
  finishes with the raw checkpoint name as `DisplayName`: say "not renamed
  yet; wait for `ModelDeployment` Succeeded", not "no match".
- **When to offer it:** only after `tune status` reports the job `Succeeded`
  with its `ModelDeployment` stage `Succeeded`. Before that, say the model is
  not yet available for evaluation or chat.
- **Putting it to work:** evaluations and runs can name the row's `Id`
  without changing anything, but a deployed agent can't name a model, so its
  requests can use the row only once it is enabled for ALE inference. Enable it
  only as [the model step](../references/cli.md#adopt-and-use)
  describes: a persistent, ALE-wide change the person agrees to, then read back.

A pipeline may have external deployment/inference/cleanup stages. If such a
stage appears in evidence, report its own outcome; do not present it as product
publication or authorize it through this playbook. Deployment creation and
checkpoint selection remain outside this integration's scope.
When monitoring, checkpoint collection or the job itself fails, use
[a paid run failed](troubleshooting.md#a-paid-run-failed-partly-failed-or-looks-unexpected)
rather than start another training job.
A `SCORING_EXAMPLE_FAILED` or `TOOL_SETUP_FAILED` setup check has its own
[recovery](troubleshooting.md#fine-tuning-setup-check-failures).

For operational investigation, read `tune diagnostics` (`jobId`); for a
failed, stale or long-Running job, add `--include-verbose-logs`.
This is a single diagnostics observation,
not a new watch or a quality/performance verdict. `jobs.diagnostics` covers
generic jobs; it is not a tuning-route replacement.

**Early, lagging and snapshot readings:**

- An early diagnostics read can return 404 before diagnostics are available.
  Report that observation and read again later; it does not prove the job is missing.
- After a cancel, `tune status` can report `Cancelled` minutes before
  diagnostics stop reporting `Running`/`InProgress`. Diagnostics may lag status;
  report both with their read times rather than reconcile them.
- The `tune start` response's `WorkspaceSnapshotMetadata.ToolsCount` is not the
  training tool count. Use the setup
  check's "Tools enabled for training" log entry. Likewise, diagnostics
  `scope.trainingSampleCount` and `scope.validationSampleCount` are workspace
  snapshot scope fields, not the consumed training set. Quote scope counts only as "workspace snapshot scope
  (not the training set)" and quote Training-stage log counts as the pipeline's
  reported training data.
- `isProgressStale` and `lastProgressDateTime` describe reported progress.
  A quiet period alone does not establish a stalled or failed job; keep an
  unavailable step count explicit.
- Compare `Input examples received` with the ALE's current Training-sample
  count when both were read. If they match, say "Evaluation samples appear
  excluded by count evidence"; if they differ, warn that the training input
  scope needs investigation. The logs list no sample IDs, so pre-existing
  Evaluation samples are **not proven held-out**. Prefer fresh post-submission
  samples for the matched benchmark.

**Failed attempts behind a Running status.** Top-level `Running` is not
healthy progress when diagnostics report failures.
Before calling a long-running job healthy, read diagnostics and report, with
the diagnostics read time and "top-level status still Running":

- `stages[].failedAttempts`, the provider stage counter;
- logged failures: the number of `StepFailed` log events, overall and per
  stage. Report the count from the logged entries alongside the provider
  counter, including any disagreement;
- a stage that ended `Succeeded` after logged failures, or a `tune status`
  stage that is `Succeeded` but still lists errors such as
  `ModelDeploymentFailed` "Job execution failed with an unknown error.":
  label them "earlier attempts failed; final attempt succeeded" ("an earlier
  attempt failed" for exactly one), not a current failure;
- the most recent Error-level log entry's `code`, `category`, `stage`,
  `retryable` and `observedDateTime`;
- any `retryable: false` entry as its own warning, even when later retryable
  entries follow;
- verbose `<CODE>_DETAILS` and `<CODE>_EXCEPTION_DETAILS` entries verbatim
  beside their `<CODE>`; they explain that error and are not extra failures.
  Quote a long traceback's relevant lines rather than paraphrasing it. Without
  `--include-verbose-logs` their absence is unread, not "no details";
- each `StepRetryScheduled` entry's stage, time and verbatim message, including
  Deployment retries. Do not compute a retry time from its prose, and say when
  a later lifecycle entry, such as `StepStarted`, `StepFailed` or
  `WorkflowCancelled`, followed it.

A non-retryable code with repeated attempts is a clear warning, not a
performance verdict or a cause. For a tool-setup code, including
`TrainingToolsUnavailable`, check [the Me connector](#the-me-connector-and-training-tools)
first, then the Environment's other connectors or tools. Offer inspection or cancellation as the
person's choice; do not cancel, retry or resubmit on their behalf unasked.
Absent fields are unknown, not zero. A terminal status keeps its earlier
failed-attempt history.

If the person asks to remove an existing deployed model, say that CLI 1.0.14
has no command for it and report a capability gap. `tune delete` removes only
the job's training data and keeps the deployment
([adopt and use](../references/cli.md#adopt-and-use)). An acknowledgement and historical
deployment success do not establish that serving or billing stopped.

## Test the quality, token and latency hypothesis

Check headroom first: when the base model already scores 0.95 or higher on a
0–1 scale on the comparison samples, tell the person "Little headroom: a tuned
improvement may not be measurable at this sample size; consider harder samples
or a resource-use-at-parity goal." It is informational, and Deep remains their choice.

Explain why training might help this particular failure or serving goal. If
an inference-strategy comparison found better answers, the hypothesis may be that training can recover
some of that quality with less inference work. It is not a promised saving or
a reason to skip skill improvements, sound grading or training-data review.
Fix a misleading rubric because it measures the wrong behavior, not merely to
raise scores; changed criteria need a new baseline.

When the supported route and approved data allow it, use these comparisons:

| Configuration | What the comparison can help answer |
| --- | --- |
| Original model + Simple | The baseline for ordinary inference |
| Original model + the approved inference strategy | Whether extra inference exploration improves the result under the same instrument |
| Actual tuned output + Simple | Against original + Simple: the weight-change effect; against original + the chosen strategy: the serving-configuration trade-off |

Hold cases, applied grading criteria and other relevant inputs fixed and retain
the actual output identity. Count equivalent whole inference work, including
nonwinning branches and relevant grading/retries, rather than only the selected
answer's tokens. Measure task-response latency separately from queue time and
the overall run duration. Keep training cost separate. Missing coverage
means the saving is not established, even if the quality comparison is usable.

These are not an automatic three-job sequence. Carry an agreed
train-and-evaluate task through its necessary actions, resolving the actual
output identity from provider evidence; ask only about new scope or spend.
If the reviewed client cannot evaluate the returned model on the intended
benchmark, report that gap before training rather than promising this comparison.

**Return:** the supported result or blocker and one next recommendation tied
to the user's goal. Production publication is out of scope. Another training
job must already be an exact authorized fixed step or receive a new decision;
there is no autonomous escalation.
