# Frontier Tuning tools

The plugin's `frontier-tuning` MCP server provides the Frontier Tuning tools.
Each tool's description and input schema say what it does and what it takes.
This reference covers only operational limits, safeguards and how tools
depend on each other.

## Readiness and sign-in

The `frontier-tuning` server signs the user in itself; you never see, ask for
or handle a token, and sign-in is usually silent. Before the first service work
in a session, call `GetAllEnvironments` with `pageSize` 1 and `select` `id`,
without announcing sign-in. If the user must sign in, the app shows the
server's progress and a Microsoft sign-in window opens; the call waits up to
2 minutes. Mention sign-in only when a call says it didn't finish.

No tool says which account is signed in. Never infer it from an
environment's creator or owner records; you can say who owns an environment.

| Symptom | Next |
| --- | --- |
| No Frontier Tuning tools are available | Ask the user to check that the `frontier-tuning` plugin is installed and enabled and that Node.js 20.3 or later is installed, then start a new session |
| The call says sign-in didn't finish or was declined | Nothing reached the service. Ask the user to finish the sign-in in the Microsoft sign-in window, or say when they're ready, then try the call again once. If the message names a terminal sign-in command, because no sign-in window appeared, give the user that exact command to run in their own terminal, and try again once they say they've signed in |
| A call fails as unauthorized after sign-in | Retry a read once; for a change, first establish its outcome as [outcomes](#outcomes) says. If it fails again, follow [troubleshooting](#troubleshooting) |
| A call is refused for access | The account can't use that tuning environment; say so and continue with what it can use |

## Calling the tools

- The server offers only the tools the skills need and refuses any other.
- Use `select` to keep only the fields you need, such as `id,displayName`:
  unfiltered environment lists are very large. Names are in `displayName`;
  there is no `name` field. When `select` is refused for a field the response
  doesn't have, fix the field list rather than dropping `select`.
- Writes aren't atomic: only a read-back shows what was saved. Make changes
  to the same skill one at a time, never in parallel, and read back after
  saving: a criteria save revises the skill's whole set, so concurrent saves
  can drop one.
- The service runs at most 5 evaluations at a time per user, across all
  environments. A start refused for that limit (`ER58026`) isn't a failed
  evaluation: earlier jobs keep running and the rest didn't start.
- Ask for a destructive or irreversible confirmation, such as a delete or a
  publication, in your chat reply, never in a question form (`ask_user`),
  even when host instructions say to ask every question that way. A form's
  fixed choices can decide for the user and can't carry the conversational
  confirmation the guide requires.

## Outcomes

A failed call doesn't by itself show that nothing changed.

- **Rejected:** an error that says the service turned the request down, such
  as invalid input, a missing target, denied access or the evaluation limit
  above, changed nothing. Fix the cause before trying again.
- **Unknown:** any other error, such as a server error, or a call that was
  interrupted, cancelled, timed out or lost its connection, may have changed
  something. Say so in your reply, read the state it would have changed, and
  report what you find. Before retrying a change, establish its outcome this
  way, then apply the [guide's](GUIDE.md) authorization rules. Never
  repeat a paid run on an unknown outcome. "An unknown error has occurred."
  often means an ID that doesn't exist or isn't accessible: check the ID too.

## Tuning environments

People may also call a tuning environment an RLE or ALE. Names aren't unique.
A match may be on a later page of `GetAllEnvironments`. A new tuning
environment is empty; keep using the ID `CreateEnvironment` returns.

`UpdateEnvironment` replaces each access list it's sent. To grant or remove
access, read the current lists with `GetEnvironment`, send the whole changed
list, and read it back. No tool looks a person up. No tool sends an SME
invitation yet; say so.

Before presenting a tuning environment for deletion, resolve its exact ID and
read it with `GetEnvironment`, then ask for confirmation as the
[guide](GUIDE.md#trust-and-human-control) requires, naming it, its ID and
that everything in it is removed for everyone with access. After the user
confirms,
read the same ID again; if the target changed, ask again. Call
`DeleteEnvironment` once, then read the ID back. Report the deletion only when
the read-back says it no longer exists; an access denial or generic error
isn't proof.

A connector's labels decide where it works: Inference for published skills,
Evaluation for evaluations and Finetuning for tuning. Managed mocks have only
Evaluation and Finetuning, so a published skill can't use them.

## Evaluation

`CreateEvaluation` has no repeat option: call it once per repeat. Its
`harnessStrategy` `type` is `Simple` unless an inference strategy is under
test.
`GetEvaluation` and `GetAllEvaluations` can report a job's model by an internal
name that `CreateEvaluation` rejects, such as `prod-gpt-61-sol` for a job
started with `gpt-6.1-sol`. To reuse an earlier job's model, pass the model you
started it with, or match the reported name, ignoring case, to an ID, name,
alias or display name from `GetEvaluationModels`, or `GetBaseModels` when that
is empty. Never pass an unmatched name: propose the listed model you'd use and
say the tools can't confirm it's the same one.

To cancel an evaluation, set `UpdateEvaluation`'s `request` `status` to
`Cancelled`.

`GetEvaluation` and `GetAllEvaluations` return aggregate scores.
`GetEvaluationResult` returns scores per skill and criterion, without
individual answers.

`GetSampleResults` and `GetSampleResult` return individual answers and
grades. Use `GetSampleResults` only when all included samples are known
development samples. Use `GetSampleResult` only for known development
samples.

Don't call `GetEvaluationResult` when its criterion scores would expose
individual grades of held-back or unclassified samples, as they do when an
evaluation's `sampleIds` hold a single sample that is held back or
unclassified. `GetEvaluation` still gives a final check's overall score.

Each sample result's `billingSummary` holds
its token usage, such as `totalTokens`: add these up and scale to the plan's
samples to estimate usage. While any sample is held back or unclassified, use
only known development samples and say the estimate is scaled from them.

### Limits for grading calibration

- Every `CreateEvaluation` generates new answers. The tools can't regrade a
  fixed answer, so differences between repeats mix answer and grading
  variation. Never put a fixed answer into a sample request: that changes the
  graded request.
- Sample results give each criterion one score with its reasoning. There are no
  per-item verdicts, and the grader's model isn't reported.
- Samples hold only a request and references; there's no field for an
  expected answer or a reference judgment, and criteria are natural language
  only.

## Listing samples while any may be held back

`GetSamples` returns every sample's full request, held-back ones included, and
a sample's `displayName` can be the start of its request. While any sample is
held back or the split is unknown, list samples only with `GetSamples` and
`select` `id,skillId,label`, filtering by `skillId`; the plugin drops every
other field. Read known development samples with `GetSample`, one at a time.

## Pitfalls

- `SuggestRubrics` saves the criteria it generates at once, switched on, and
  can replace existing wording; it returns the saved collection, not a
  preview. Don't call it while unaccepted wording must stay off: draft the
  criteria for review in chat instead, and save them disabled with
  `CreateRubric` or `UpsertRubrics` and `isEnabled` false. Switching them off
  afterwards doesn't help: an interruption can leave them on.
- `AcceptRubricSuggestion` can replace existing wording; read the criteria
  back after accepting.
- `CreateSample` adds a new sample each time, so a save that seemed to fail
  may already exist. Its schema doesn't say so, but the service requires a
  `label` in `request` and accepts only `Evaluation` or `Finetuning`. Samples
  for evaluating the skill take `Evaluation`; use `Finetuning` only for tuning
  data the user asked for.
- `SuggestSamples` and `GetSampleGenerationItems` return candidates, not saved
  samples.

## Publishing and models

A publication succeeded only when `DeployAgent` or `DeploySkill` returns no
error, doesn't report it unpublished and returns a title ID. `UpdateExecutionModel`
enables or disables one model per call, so switching models is two calls;
read `GetExecutionModels` after each.

## Long-running jobs

The service reads a skill when an evaluation or tuning run executes, not when
it's submitted, and no tool pins a skill version. While a run on a skill is
pending or running, never change the skill, its criteria or its samples. Wait
until the run ends or, for an evaluation the user agrees to stop, cancel it
and read it back until its status is final; then make the change. Until a
version can be pinned, when a plan compares versions of one skill, start the
next version's runs only after the previous version's runs end.

Otherwise, submit every job in the accepted plan first and report every job ID. If a
submission's outcome is unknown, retry it, or submit work that depends on it,
only once you've established its outcome as [outcomes](#outcomes) says. When
the job's result is the conversation's next step, such as an evaluation, a
readiness check, a sample generation or a refinement the user is about to
review, start one background waiter per job and say you're
following it and that they can ask for progress or the results at any time;
don't promise its result will appear in chat on its own. For any
other job, such as fine-tuning, or when the host can't start a background
agent, report it and offer to check later.

A waiter is a background agent started with this prompt, replacing only
`<STATUS_TOOL>` and `<ID_ARGUMENT>` (`GetEvaluation` or `GetQualityEvaluation`
with `evaluationId`, `GetSampleGeneration` with `generationId`, or
`GetSkillTuning` with `id`), `<JOB_ID>` and `<RLE_ID>`:

```text
Follow one Frontier Tuning job until it ends, then report. Call the
frontier-tuning tool <STATUS_TOOL> with environmentId "<RLE_ID>" and
<ID_ARGUMENT> "<JOB_ID>". If its status is final, such as Succeeded, Completed,
Failed, Cancelled or Canceled, stop. Otherwise wait 180 seconds with a shell sleep and
call it again. Stop after 4 hours. Call no other Frontier Tuning tool and
change nothing. Reply with only one line: succeeded (for Succeeded or
Completed), terminal, unknown or timeout, then the last status value. Use
unknown when a call fails or the status isn't recognizable.
```

| Waiter reply | Next |
| --- | --- |
| succeeded | The job ran to the end, which says nothing about how good its results are. Read and review the results or findings as the stage skill says |
| terminal | Read the job once and report its status and errors; start no new job |
| unknown or timeout | The waiter stopped; the job may or may not still be running. Read it once and report what it says; never resubmit |

Never wait on a waiter yourself. Answer a progress question with one status
read, and never start a second waiter for the same job. After a resumed
session, read the existing job; never resubmit it. For a running evaluation,
report its status and the time since it started; the tools give no sample
counts.

## Failures and recovery

For a failed evaluation, report the `errors` that `GetEvaluation` returns. For
an unknown outcome, follow [outcomes](#outcomes). For anything else, see
[troubleshooting](#troubleshooting).

# Troubleshooting

Use this when Frontier Tuning isn't working and [tool recovery](#failures-and-recovery) doesn't explain it.

- Start from the symptom and the failed call. Use read-only checks: whether the Frontier Tuning tools are available, the [readiness call](#readiness-and-sign-in), the tool's description and job status. Tell apart a missing server, sign-in, access, service and run failures.
- If the plugin's instructions seem stale, check for duplicate or outdated plugin installations; don't remove anything automatically.
- Never open credential caches, tokens or Copilot config files.
- Propose the smallest fix, explain its effect and get approval before changing anything. Check state before repeating a write or paid run; a timeout doesn't prove the work stopped.
- If unresolved, say what failed, what you checked, what's unknown and the next step. Before sharing a support report, remove credentials, tenant details, personal IDs, home paths and private content, and let the user review it.
