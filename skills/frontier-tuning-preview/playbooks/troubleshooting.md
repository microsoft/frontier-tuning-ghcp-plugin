# Troubleshooting and resuming work

**Outcome:** observed facts, a bounded diagnosis and the next permitted action;
not another blind retry.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | A blocker, inconsistent result, interrupted session or request for news about an identified run |
| Evidence | Known target/run IDs, previous intent and receipts, current scoped observations and unresolved effects |
| Next decision | The smallest useful read, a specific missing human decision, or escalation of a named capability/ownership gap |
| Exit | Observed facts, uncertainty and one next action; rejoin the original stage rather than restart or replay it |

Reuse the [conversational working context](../GUIDE.md#session-context). Do not
assume it was saved persistently, or ask an experienced user to repeat known
setup. If an integration is unavailable, say which source could not be read;
do not invent research findings or reinterpret authentication as a model defect.

Read [the evidence contract](../references/evidence.md). Recover exact
workspace/run IDs from the conversation or agreed handoff.
Use the [CLI contract](../references/cli.md)
to separate a missing command from a generation/transport limitation, service
denial or absent helper. Directory browsing does not select a recovery target
or transfer earlier approvals.

## First read

1. Reuse known target/content/run identities. Quietly correct harmless quoting
   and read errors within scope. If an effect is unresolved, inspect its exact
   target through the matching CLI read:
   `evaluate status`/`evaluate results`, `executions get` or `tune status` for the
   actual run kind, preserving its ID and exact `workspaceId`.
   Do not call retired helpers or invent a receipt.
   A known pre-dispatch refusal means the request was not sent: preserve the
   unused target and exact content, without a new ALE ID or reapproval ritual.
   Honor human cancellation. Never silently replay an unknown actual effect.
2. Distinguish extension registration, reviewed client, authentication,
   provider reachability and target access with the Onboarding playbook.
   Retry a failed **read** through its supported path; never use a write probe.
3. Read the requested job/evaluation and relevant execution diagnostics.
   `executions diagnostics` needs the owning `evaluationId`. A run outside an
   evaluation uses the supported execution read and any returned diagnostics.
   For tuning, read `tune diagnostics` with the exact `jobId`, adding
   `--include-verbose-logs` for a failed or stale job. Generic job diagnostics are
   the generic jobs route, not a tuning-route replacement. Keep evaluation and
   optimization diagnostics in their own job-family contracts.
4. Preserve both successful sections and failed reads. Missing records, an
   empty per-skill trace or a bounded list cannot prove the activity was absent.

For an Environment-role denial, preserve the exact ALE and required role
and seek its owner's assistance. Do not downgrade clients, change identity or
grant permissions automatically. A preview-terms notice is not an authentication
defect; handle it as in [Preview terms](setup.md#6-preview-terms), before the explicit login.
For a missing or expired sign-in, follow [Sign in](setup.md#5-sign-in), with the
person's approval at each step.
Never infer authorization from a read error.

For a pending execution requiring user input, show the actual request and
use a supported CLI response operation for that execution route. Preserve
an unavailable response capability as a blocker. Re-read the execution after
an acknowledged response before claiming it resumed.

## A paid run failed, partly failed or looks unexpected

This covers a `chat` trial, evaluation, generation, refinement or
training job that failed, or whose output the agreed run should not produce. It
includes a `Completed` wrapper around a failed child skill or tool:
`executions get` shows a child `"Status": "Failed"` with an `ErrorResponse` such as
`ErrorCode` 5, `The skill failed before completion.`, and diagnostics show
`This call failed before completion.` It also covers any other provider call
whose result looks wrong.
A known pre-dispatch refusal did not run and is not a paid run; for a
`chat` with `skillId` refused with HTTP 403 `ER56022`, see
[DirectSkill not enabled](tuning-flows.md#if-directskill-is-not-enabled-er56022).
An evaluation refused with HTTP 400 `ER07011` ("The specified base model was
not found among the workspace's available models") created no job. For a
fine-tuned model it usually means `BaseModelName` carried the row's checkpoint
`Name`; use its `Id` instead ([fine-tuned model identity](model-tuning.md#fine-tuned-model-identity)),
and confirm the producing tune's deployment has `Succeeded`.

1. **Diagnose from existing evidence.** Read that exact run's status, detail and
   diagnostics (`executions get`, `executions diagnostics`,
   `evaluate status`/`evaluate results` or `tune status`) and its effective setup: skill, model
   identifier, strategy, inputs and client. Compare that setup with the saved
   resources and catalogue reads (`skills get`, `models list`). Repeating a
   read is fine; a new submission is not a read.
2. **Explain the likely cause** with the evidence behind it, or say it is
   unknown. A plausible setup defect is a correction to propose, not a reason to
   rerun and see.
3. **Ask before any additional billable trial.** Propose one trial: say what it
   changes from the failed run and which result would distinguish the
   hypotheses. Prefer changing one suspected cause; an unchanged repeat only
   tests for a transient fault, so say that plainly. The failure, your
   recommendation or the original request is not consent for more spend.
4. **One agreed diagnostic trial at a time,** then diagnose again. Never loop
   "for reproducibility" or to confirm: repeating the same setup rarely
   separates causes, costs each time and, on native runtime, can repeat real
   business effects.
5. **Never auto-resubmit** and never retry a write whose outcome is unknown;
   recover it with exact reads, such as `samples list` for the exact ALE.
6. **Diagnose with existing resources.** Before creating or deleting a sample,
   skill, rubric or tool to investigate, ask: say what will be created or
   deleted, why an existing resource or read cannot answer the question, and
   how it will be cleaned up. A diagnostic resource is real provider state: a
   Training sample joins whole-ALE training scope, and deletion has no restore
   command.

This is informed consent for new spend and new resources, not a ban. A person
may ask for a specific number of trials, a diagnostic resource, or agree a fixed
plan upfront, such as the Deep arms; carry out exactly that without asking
again.



## Progress across observations

Track source/read time, reported phase, resubmissions, expected/completed/graded
counts, original submittedAt or labelled earliest observation, and mutable
provider Created separately. Missing counters are null, not zero.

Start each report with the [stage line](../references/conversation.md#progress),
such as **Baseline · Running**. Derive elapsed time as
[While a run is in progress](tuning-flows.md#while-a-run-is-in-progress) says.

Repeated Executing-to-Submitting transitions with increasing resubmissions mean
**not progressing**, even if Status is Running and error fields are empty.
This pattern does not by itself distinguish infrastructure from configuration.
One changing timestamp, one flat counter or a status reversal is not recovery.
Do not invent an ETA.

Job-list, run-results and diagnostics views can disagree or lag in either
direction, including Failed returning to Running. Preserve all relevant
observations and old failure reasons with their times. Do not select one
universal authoritative field or overwrite a historical error as though it
never happened.

Completed executions and scored results answer different questions. Zero
completed executions and no scores provide no baseline. Completed executions
with no numeric rubric scores also provide no quality baseline. Diagnose
grading separately from execution; do not start tuning from an ungraded run.

## Tool and grading investigation

Inspect outer status, output, subsequent recovery, exact call IDs/inputs and
available attempt/tree boundaries. A perfect behavior grade can describe correct
failure handling while a prerequisite write failed. A `Completed` wrapper can
contain an error. Label local interpretations and preserve raw provider facts.

Do not infer an agent retry from submission RetryCount or flattened repeated
entries, especially when inputs differ. If grader claims and traces disagree,
report unresolved grading/input scope. No forced deduplication or invented
per-check verdicts.

Check cross-layer policy and stored/effective instructions before attributing
behavior to an edit. A blank Prompt, timestamp correlation or `jobs.diagnostics` error
is not sufficient evidence of causation.

After an edit, apply [change impact](../references/evidence.md) to sample
and rubric identities, criteria and actual grading coverage. Treat attention
dilution or a proposed schema change as a hypothesis/versioned contract question,
not a proven cause or deployed capability.

## Initialization and pipeline-stage failures

For uncertain creation, read the known exact target (`environments get`).
Creation and population receipts left by earlier versions are no longer read;
the recovery read is the provider target. Keep prepared/reported-not-run
separate from unknown actual effects. A ready-only response without target
identity cannot establish the workspace. Do not resubmit initialization to
recover, and preserve actual bindings and history rather than recreating content
to evade an earlier limit.

Skill and rubric refinement have separate first-page/status/detail reads.
Use the exact refinement ID when known; absence from a page is not absence of
the job. `NotFound` and not-finished notes are not completed empty outputs.
Refinement starts with a missing response remain unresolved; do not retry them.

For a selected application that is stale, partial or unread, retain the original
proposal and read the exact skill and rubric state through the CLI. Do not
resubmit refinement or switch to an unreviewed update to get past the problem.
Once supported application is verified, continue the agreed reevaluation;
changed criteria need a new comparison baseline.
For rubric generation, inspect its retained generation result before another
attempt. Saving selected checks must not generate them again or substitute a
short description for the full saved instructions.

For a [native trial](harness-tuning.md#native-trial-on-one-request), recover
its exact execution rather than replaying the prompt.

For a new workspace, use the transport-specific [creation contract](creation.md).
A seeding init's `IsWorkspaceReady: false` can accompany partial initialization or an
early return before persistence. Read the exact target and available default-skill-generation state.
Do not repeat init or infer that a missing workflow-list row means no workspace.

For training, distinguish status-read failure, event-read failure, provider
terminal failure, monitoring-component failure and checkpoint-metric exhaustion.
A monitoring failure does not establish that the provider job stopped.
A succeeded provider job can still have
unavailable checkpoint metrics or fail a later pipeline stage. Diagnose the
failing stage and preserve the original provider job identity before considering
any new work; another training job needs the person's agreement, as
[above](#a-paid-run-failed-partly-failed-or-looks-unexpected).

Retrying a bounded status/event read is not retrying job creation. A pipeline
option that cancels on monitor failure is not permission for this integration
to cancel automatically. Preserve cancellation requested/confirmed/failed
observations separately and respect the current mutation guard.

### Fine-tuning setup-check failures

`SCORING_EXAMPLE_FAILED` is the pre-training scoring check: the grader scores a
validation example and returned an error. It is not a low score and says nothing
about the rubric's quality. Treat it as likely service-side. Do not rewrite
rubrics, samples or instructions in response. Report the code with the exact job
ID and ask before any new or repeated training job; a paid retry is the
person's decision. The provider may repeat the stage itself while the job
reports `Running`; that is not a new submission.

`TOOL_SETUP_FAILED` means training could not prepare the agent's tools. Check
the `Me` connector first: read the ALE's `environments get` Tools and follow
[the connector diagnosis and privacy rules](model-tuning.md#the-me-connector-and-training-tools)
before asking about another job. An enabled connector is a lead, not an
established cause. Other enabled default connectors are
not verified; they may affect training tools. A verbose
`TOOL_SETUP_FAILED_DETAILS` entry names the tools that could not be prepared;
quote it. Never infer `Me` from `tools discover`.

`TrainingToolsUnavailable` means the service found no tools available for
training before starting it. It can name the default `Me` connector. Check `Me`
first in the same way: read the Tools, tell the person and ask before disabling
`Me` or starting another job.

Read these codes' `*_DETAILS` and `*_EXCEPTION_DETAILS` entries with
`tune diagnostics "<job-id>" --include-verbose-logs` and report them verbatim beside the
code. A scoring detail ending "(The scoring check could not be completed)"
supports the likely service-side reading above; a traceback is evidence, not a
diagnosed cause.

## Cancellation, automation and escalation

CLI 1.0.14 has no command to remove a tuned model's deployment; `tune delete`
removes only the job's training data and keeps the job record and deployment.
To check a deployment's state, read the exact job (`tune status`)
and `models list`.
`DeploymentDeleted` is an acknowledgement; `NotFound` does not
prove removal. Historical successful deployment stages are not current serving
or billing evidence. Retain `deployment-outcome-unconfirmed` when those facts
are unavailable; do not change selection or start replacement training as
recovery.

Use [bounded recovery](../references/resume.md) before declaring the task
stuck. Follow named recovery actions and exact references; ask before an
alternative changes scope, meaning or effects. Do not replace an ineligible
repair with a fabricated digest or a broader command that skips the failed check.
Keep any requested incident report scoped to sanitized, observed facts.



For source enablement failures, inspect the CLI result
and read the source back (`tools get`). Distinguish the registered
source ID from callable names and built-in toolsets. A stale catalogue or
missing prospective actions requires a fresh review or explicit unknown-scope
decision, never an alias/file bypass or replay.

A refusal reporting that the ID is not a registered source is a different
finding from a review or read failure. Check whether the name is a built-in
Environment toolset before repeating anything: no source operation changes those,
so the person needs
[the toolset answer](../references/cli.md),
not another command. Never report a disabled toolset as a command-policy refusal.

For an issued historical handoff, use its recorded facts only to understand
intent and avoid duplicate effects. New recovery uses exact CLI
reads and fresh supported calls; do not replay local authority or treat old receipts
as provider state.

Read the exact run on a request for progress or under the agreed monitoring
scope. A notification or local waiting timeout is separate from the service
state. An unread result supports a status/gap report.

Cancellation acknowledgment is not settlement evidence. Frozen timestamps
cannot distinguish cancellation from a stall. Backend-confirmed cancellation
and stale read projections can coexist. Keep their source and time; the guard
continues to block cancellation without a supported recovery path.

Do not automatically re-cancel, resubmit, schedule a recovery probe or leave a
spending loop. If the person asks for monitoring, agree read-only scope,
cadence/stop conditions and ownership separately. Review stale scheduled prompts
before they can trigger old recovery actions; do not silently change schedules.

For escalation, preserve exact identities, observations, attempted reads,
error categories and remaining hypotheses. Use the existing evidence-capture
plan/token flow for requested capture, reviewing material sensitive-content,
destination and retention choices. Routine transport/receipt files are not a
separate storage question. Do not persist raw provider data merely because
diagnosis is difficult.

**Return:** what is known, what remains uncertain, whether quality evidence
exists, and the one decision/action needed next. Resume the original playbook
only when its prerequisite is actually established.
