# Optimization: understand, change, evaluate and decide

**Outcome:** an observed comparison and an explicit retained version or
unresolved decision. Use the [conversation contract](../../shared/conversation.md)
for questions and short stage and status updates.

## Understand the result and choose a change

Establish the goal before the resources. When someone asks to improve a skill
without saying what is wrong, find what they want to improve or what they
have seen: a failing or weak answer, a score, an evaluation run or a cost or
speed concern. When the skill can be found, read its existing evaluations
first and ask about the goal alongside what you found. When it can't, the
first question asks about the goal and may ask which skill in the same
breath, but never asks only for IDs or a path. Then ask only for what the
next operation needs.

Reuse the reviewed [Evaluate results](../../frontier-tuning-evaluate/references/results-review.md) and the person's next-step decision about them,
starting from the Evaluate record when one exists. Read
[reading the record](../../shared/evaluate-record-reading.md) to find it and
before proposing a change.
For a standalone experiment the person explicitly requested, inspect that
experiment's identified result instead.
Propose the concrete failure or resource-use goal, starting from the record's
highest-ranked confirmed failure mode or saying none is confirmed, and tune
once the person agrees, as
[reading the record](../../shared/evaluate-record-reading.md) says.

For a failure goal, find the cause before choosing a change. Read the failing
runs behind it, such as its failure mode's example runs. Read the
instructions of the skill version that ran; the results name that version.
Write [failure notes](../../shared/failure-notes.md)
on those runs, and aim the change at the cause they show. Say which result on
the development samples would show the change helped and which would not.

Show one proposal and what must stay the same, and let the person decide, per
[proposal review](../../shared/conversation.md#review-a-proposal). Before the first edit
to the skill, start the proposal with any unresolved lenient disagreement, as
[reading the record](../../shared/evaluate-record-reading.md) says. Before any
edit while no hold-back is agreed or explicitly declined, follow it with the
[hold-back](../../shared/hold-back.md) when one is due. If the person approves
the edit without answering something you recommended, say you're going ahead
without it in the next question or, when nothing more is asked, the next reply.
Ask the person about a material unresolved choice,
not whether to repeat routine bookkeeping.

| Proposed change | Procedure |
| --- | --- |
| Clear local instruction correction, provider refinement or a bounded climb | [Skill tuning](skill-tuning.md) |
| A check that looks inaccurate or incomplete | Evaluate's Rubric tuning, as [changed checks or examples](#changed-checks-or-examples) says |
| Examples that miss the task | Setup, as [changed checks or examples](#changed-checks-or-examples) says |
| Required tools or knowledge | Supported [CLI](../../shared/cli.md) and [resource saving](../../shared/environment-operations.md#save-resources) route |
| Inference strategy | [Inference](inference.md) |
| Model weights | [Model tuning](model-tuning.md) |

Call model-weight work "model training" or "fine-tuning", not just "making
a change". A direct instruction edit remains valid without a provider
refinement job.

### Changed checks or examples

Optimize keeps the evaluation criteria and examples as they are. For a check
that looks inaccurate or incomplete, recommend Evaluate's
[Rubric tuning](../../frontier-tuning-evaluate/references/rubric-tuning.md)
and let Evaluate decide. Examples that miss the task go back to Setup. After
either change, earlier scores aren't comparable, and stricter checks show
neither an improvement nor that the agent was "not worse". Keep the earlier
results, establish a fresh baseline through Evaluate and claim no uplift over
the old score.

## Quick, Light and Deep

These are optional recipes, not stages or a ladder. Each changes one lever:
Quick changes how the model searches for an answer, Light changes the
instructions and Deep changes the model's weights. Start where the person's
inputs already are; each is a valid place to stop. A standalone `Simple`
trial, an instruction-only edit or direct fine-tuning needs none of them
first.

| Recipe | A good fit when | Needs | What changes | Procedure |
| --- | --- | --- | --- | --- |
| Quick | The instructions look right but answers vary, or the person wants a fast try without editing the skill | One skill and one agreed request; optional tools | Quality checks when none exist, then optimized inference with `TreeSearch` or `BestOfN`; instructions and model unchanged | [Quick](inference.md#quick-quality-checks-plus-optimized-inference) |
| Light | Failures trace to missing, unclear or wrong instructions | Skill, quality checks and reviewed development samples | Instructions, verified before reevaluation | [Light](skill-tuning.md#light-reviewed-samples-and-refined-instructions) |
| Deep | Instruction changes have stopped helping, or the goal is the same quality at lower serving cost | Suitable Training samples and a stable skill and checks | A fine-tuned output model, only when the provider returns one | [Deep](model-tuning.md#deep-fine-tuning-with-a-matched-comparison) |

Recommend one recipe from the evidence and say why; the person chooses. The
fit column gives reasons to weigh, not conditions a recipe must meet.
None of them changes existing checks; a check that looks wrong follows
[changed checks or examples](#changed-checks-or-examples).

Whether a result is satisfactory in real work is the person's judgment; a
rubric grade alone is not a verified or complete outcome. Do not add
generation, change grading or increase spend just because a recipe mentions
that feature. Choosing a recipe promises no uplift, token saving or latency
benefit.

Scores from different recipes are a before/after only when the cases, checks
and other inputs match, as [compare runs](../../shared/evidence.md#compare-runs)
says.

## Choose the cases

The command lines in these references are templates. Replace IDs and content
with exact observed values and the person's agreed request, and name the exact
ALE with `-e` on every call. The sample pairs in them are illustrative, not a
minimum or a quota.

After the first mention, call sample prompts **samples**.

Choose explicit development and calibration sample IDs before any refinement,
climb or training step.
Keep [validation samples](../../shared/evaluate-record-reading.md) out of every
earlier step, verified by sample ID. Reuse saved samples instead of adding
duplicates, and never silently expand the selected cases.

## Apply and evaluate the accepted plan

Before writing, preserve all fields the change can affect: prompt, name,
description, checks, knowledge, enabled state and relevant model and tool
settings. Explain which shared state the change affects and any part you
can't restore. A promise to keep the accepted version untouched requires a
supported isolation mechanism, established before applying a candidate. An
in-place edit alone does not provide that isolation. If you cannot establish
one, explain that limitation. A separately requested, supported in-place edit
can proceed instead once its impact is reviewed. It does not preserve a
baseline or establish improvement.

Show the instruction diff or exact proposed operation. Keep sample IDs and roles, settings
and the accepted scope together. After applying the change, read back the
changed and preserved fields.

Evaluate with the same checks, relevant configuration and repeat count as the
baseline, so only the intended dimension differs, on the samples
[Keep, restore or review](#keep-restore-or-review) compares. Put it, and any
baseline it needs, such as a fresh one after
[changed checks or examples](#changed-checks-or-examples), in the cost
question [Optimize](../SKILL.md) requires before evaluation. When the
candidate run has fewer repeats than the baseline, such as after the person
asks for fewer, or either run has fewer than three, say so with the plan in
its chat-only turn before the cost question, as
[proposal review](../../shared/conversation.md#review-a-proposal) says. Under
three, add that the comparison can't show an improvement, as the
[noise label](../../shared/evidence.md#noise-label) says. Start it as
[start an evaluation](../../shared/evaluation-start.md) says, then wait for it
as [wait for an evaluation](../../shared/cli.md#wait-for-an-evaluation)
describes.

Report each provider `Score` as returned beside its declared `ScoringScale`
([why](../../shared/evidence.md#scale-fit)). A grade measures the checks, not
real-world business completion, and a simulated or virtualized evaluation
write is not live persistence. Never call a result "verified" or a "complete
outcome" from a grade alone; say it is rubric-graded, and simulated where the
evaluation was virtualized.

Diagnose a failed, partial or unexpected paid run before submitting anything
new, and ask before each additional billable trial, through the owning
operation: [native execution](../../shared/native-trial.md#native-execution-recovery),
[evaluation](../../shared/evaluation-failures.md),
[refinement](skill-tuning.md) or [training](model-tuning.md#training-failures).

## Keep, restore or review

This is **Review & decide**, not automatic acceptance after a higher score.
Read [compare runs](../../shared/evidence.md#compare-runs) and
[reading the record](../../shared/evaluate-record-reading.md) before
comparing. Compare on development samples only; held-back samples wait for
the final check before a keep.
If the baseline also ran those, say the comparison covers these N development
samples; it needs a development-only baseline of the version before the edit,
and without one makes no paired improvement claim. When the samples and checks
match, show which samples went up, down or stayed the same, grouped by
the record's confirmed failure modes when it has them, and before-and-after
answers for at least one sample of the targeted failure, even without a
measured noise band. Close the comparison with each of these:

- Give a delta only where compare runs allows it, with its
  [noise label](../../shared/evidence.md#noise-label).
- Name each regressed sample or check as a regression, even when the mean
  rose, and don't explain it away; it is a trade-off for the person to weigh.
- Say whether the improvement is established. Recommend exactly one next
  step and its reason, such as a result choice, more repeats through Evaluate
  or stopping, without starting it; it needn't force a keep or a restore. When
  a sample or check regressed, the recommendation weighs it beside the gain.
- Explain observed usage without inventing prices or savings.
- Unless the person already judged the revised answers, ask whether they are
  better.

Show the comparison, closed as above, in a chat-only turn, as
[proposal review](../../shared/conversation.md#review-a-proposal) says for a
host that hides chat sent with `ask_user`. Then ask with the native result
choices **Keep this version**, **Restore the previous version** or **Review
more detail**. Accepting a recommendation outside these choices leaves the
keep or restore pending.
Offer only supported options and explain any collateral effects.
Wait for the human decision before another round or a deployment handoff.
Automatic command permissions and prior cost acceptance do not select a result.
Record a keep or restore in the
[Evaluate record's runs](../../shared/evaluate-record-reading.md).

- If the person keeps the version, read the retained state and identify the
  next baseline. Keeping a satisfactory unchanged version is also valid.
- If the person restores, re-read the current state before writing. Keep any
  intervening edits you detect for a new decision. When only the prompt
  changed, prefer `skills update "<skill-id>" --prompt "<original-prompt>"`,
  passed as [instruction edits](../../shared/skill-save.md#instruction-edits)
  shows. This has a concurrent-write race window. A whole-skill
  [version rollback](../../shared/cli.md#common-operations) restores that
  version's checks too, so it is its own approved change. When those checks
  differ from the current ones, it is a check change that resets the baseline,
  as [changed checks or examples](#changed-checks-or-examples) says. Restore
  other changed fields through their own verified route. Verify the result
  against the restored version as
  [verify the complete save](../../shared/skill-save.md#verify-the-complete-save)
  says, and call the restore verified only when it matches. Report a partial
  or unsupported restore rather than claiming the whole configuration was
  restored.
- If the person wants to review more detail,
  [answer from the existing evidence](#answer-a-narrow-question) first, then
  offer the same three choices again. More paid runs require a new plan and
  cost selection.

After a keep or restore, state the outcome: the kept version, or whether the
restore verified. Recommend one next step with its reason, such as another
round on the next failure mode, Evaluate for an open check, Deploy after a
keep, or stopping at the agreed goal or limit. Give the recommendation's
reason even when the person explained their decision. Show these in a
chat-only turn, as
[proposal review](../../shared/conversation.md#review-a-proposal) says. On a
host that hides chat sent with `ask_user`, when the person chose in a
question, complete and record the keep or restore. Then ask one short
question with only **Pause here**. It states only the outcome, the saved path
after a report write in that turn, the
[record-write sentence](../../shared/evaluate-record.md#save-the-record), and
that a recommended next step is ready when they continue. End that turn
asking nothing more, since its chat stays hidden. When they continue or ask
what's next, show the recommendation and reason in a chat-only turn. In that
turn, always offer stopping, and the report as
[when to write](optimize-report.md#when-to-write) says. When their reply
leaves the next step open, ask the short next-step question.

Stop at the agreed goal or limits, or when the person asks. Never add
experiments just to produce an improvement; further optimization starts by
understanding the next gap. A satisfactory version the person keeps can move
on to the `frontier-tuning-deploy` skill
([Deploy](../../frontier-tuning-deploy/references/deploy.md)), which asks for
its own separate choice. Once the person
declines or changes a recommended next step, or keeps a version against your
advice, don't raise it again in later Optimize turns of this conversation
unless new evidence gives a new reason. For a decline recorded in an earlier
session, [reading the record](../../shared/evaluate-record-reading.md) says what to
recommend. The [report](optimize-report.md#contents)'s Limitations still
name a keep against advice. After that keep, another round on the next failure
mode is still a fine next step.

### Answer a narrow question

Answer a narrow question about results the person already has, such as why
a sample regressed, why one failed or which check moved. Use the comparison,
the sample answers and their check results. A narrow question isn't a
request for a new round. Start no runs, don't restart the loop and end with
at most one recommended next step.

## Report what was tried

An [Optimize report](optimize-report.md) records what was tried. Write or
offer one as its [when to write](optimize-report.md#when-to-write) says.
