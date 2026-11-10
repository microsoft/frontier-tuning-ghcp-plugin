# Skill tuning: instruction edits, refinement and bounded climbs

**Outcome:** a skill-refinement proposal or instruction edit, the selected
changes saved and verified, and a qualified follow-up result, or a specific
blocker at the unfinished step. Preserve the accepted configuration when the
task requires it; do not imply that an in-place edit preserves a baseline.
Drafting a new skill is Setup.

Read [the evidence contract](../../shared/evidence.md) and
[resource saving](../../shared/environment-operations.md#save-resources).
Before an edit, read the [CLI field contract](../../shared/cli.md).
`--prompt` changes instructions and `--description` changes picker text.

## Manual instruction change or refinement job

For a clear missing instruction, show a direct edit and explain how the next
evaluation will check it. For broader recurring failures, recommend **Skill
refinement**, which proposes changes, applies the selected ones, verifies them
and reevaluates. Explain how the two routes differ rather than forcing every
correction into a paid refinement job. Use supported [refinement operations](../../shared/cli.md).

When the first trial or evaluation's response skips or misinterprets the intended procedure,
propose a concrete correction or case-scoped Skill refinement
and name the failed case or check it could improve. Explain why that change
fits the cause; the next comparable evaluation must test
the expected improvement under unchanged grading. A user-requested
instruction experiment need not wait for a scored baseline. Label its expected
benefit as an unmeasured hypothesis, not a recommendation based on the first result.

Both routes produce a candidate, not automatic improvement. A skill-refinement
job is a provider optimization request; it is separate from editing instructions
in chat, from harness inference strategies, and from model-weight training.

After reviewing the exact skill and the agreed development and calibration
sample IDs, start the proposal with `skills refine start --skill-id "<skill-id>" --mode instruction`
and a repeated `--sample-id` for each approved **Training** case.
Preserve exact saved sample roles and associations. A saved role does not make a sample eligible for the service ([refinement contract](../../shared/cli.md)).
Do not silently expose unrelated cases to an optimizer, and keep
[final validation samples](optimization.md#choose-the-cases) out of it.

Review the [sample cap](../../shared/cli.md#common-operations), explicit or
default, before spending.

Preserve the returned refinement ID. Read `skills refine status "<refinement-id>"`
and `skills refine detail "<refinement-id>"`. Read one history page only when needed, or read status and detail
with the exact `refinementId`. A lost or empty start response is unresolved,
not permission to re-run it. A not-finished or NotFound note is not an empty finished proposal.
Refinements publish no stage detail. While a run is Running, report "no progress
reported for N min" from the read time and `LastModifiedDateTime`, and never
report a stopped job. A Finished detail proposed no instruction change when it
has no `Prompt`, has `ValidationScores` 0.0/0.0 without `PerSampleDeltas`, and
has empty failure clusters. Say "Finished, no change proposed". There is
nothing to apply, and it is not a ready proposal. Suggest one next step, such
as a direct instruction edit, another refinement or stopping. Another
refinement is a new billable run and the person's choice.

Present progress and the completed proposal in chat. Apply only the reviewed
run, then read back the exact skill.

Detail may contain a skill definition **and** revised rubrics. Review them as
separate changes, including prompt and description shadowing and any knowledge
changes. Its `SkillDefinition.Tools` can list platform tools.
[Apply](../../shared/cli.md#common-operations) leaves those tools out; never
add them by another route. The refiner's
validation score or failure analysis is not an independent
post-application agent evaluation.
Optimize starts refinement with `--mode instruction`; `rubrics` and `both`
change the checks, which is Evaluate's
[Rubric tuning](../../frontier-tuning-evaluate/references/rubric-tuning.md).
Capture the current skill before applying, because nothing restores it
automatically and [apply](../../shared/cli.md#common-operations) has no
refinement-only undo. Restore it by hand, or, where the tenant supports it,
with a whole-skill version rollback, as
[restore](optimization.md#keep-restore-or-review) says. After approval, send
`skills refine apply "<refinement-id>" --skill-id "<skill-id>" --yes` once,
then verify the changed and preserved fields. If apply returns 404, a new run
is the person's choice.
A proposal or handoff is not saved state. Never reconstruct a generic update or
switch transports to evade a refused application.

When you need historical definitions, use the exact skill and configuration
[archive read operations](../../shared/cli.md). Treat an empty result as
ambiguous because a missing version can read as empty.
Archive availability does not prove which version a run used or authorize
rollback, isolation or adoption.

A check that looks inaccurate or incomplete goes to Evaluate, as
[changed checks or examples](optimization.md#changed-checks-or-examples) says.

## Light: reviewed samples and refined instructions

Light uses reviewed samples as evidence to improve the instructions, with the
checks unchanged. Select actual development and calibration
cases, not final validation cases or a default whole-skill collection, and
retain separate Evaluation cases for the comparison.

```
frontier-tuning -o json -e "<ale-id>" skills refine start --skill-id "<skill-id>" --mode instruction --sample-id "<development-sample-a>" --sample-id "<development-sample-b>"
frontier-tuning -o json -e "<ale-id>" skills refine detail "<skill-refinement-id>"
frontier-tuning -o json -e "<ale-id>" skills refine apply "<skill-refinement-id>" --skill-id "<skill-id>" --yes
```

The sample pairs are illustrative; [choose the cases](optimization.md#choose-the-cases)
first. A clear missing instruction can be a direct edit instead of a
refinement job.

These are staged calls, not a batch. Wait for each actual proposal and review
its selected changes, then apply and read back as the refinement steps above
describe before the next step.
Report [elapsed time](../../shared/evidence.md#elapsed-time) while waiting.
Current public samples reference one skill;
read the skill's checks and actual graded snapshots when establishing the
measurement.

A proposal, application acknowledgement or internal refinement score is not
measured agent improvement.

## Hill climb

A hill climb is a measured version of Light and one option
within it, not a required stage; the staged calls above remain valid on their
own. Each round makes one root-cause change from development failures.
Recommend keeping a candidate when its agreed target beats the baseline
[noise band](../../shared/evidence.md#noise-band-and-headroom) on the
development samples, its held checks hold and its result on the held-out
calibration samples, which are separate from the final-validation cases,
hasn't fallen, as below. When
untouched final-validation samples exist, a confirmation run on them then
decides, against a threshold agreed in the plan, whether to adopt the best
version. Before
each round's first start, read the checks with `rubrics list --skill-id` for
the round's [rubric version](../../shared/evaluate-record.md#rubric-version).
Use [start an evaluation](../../shared/evaluation-start.md)
for evaluation and repeat commands, then start waiters as
[wait for an evaluation](../../shared/cli.md#wait-for-an-evaluation) says.

Calibration samples are ones the climb never reviews or sends to refinement.
Use their results, and the confirmation run's final-validation results, only
as aggregate scores from `evaluate compare` and
grading counters from `evaluate diagnostics`, which never returns answers.
For those jobs, these replace the `--samples` read after a waiter
succeeds. Never read, show or quote one of their samples' answers, grades or
reasoning, so the samples stay held out. Calibration has risen or fallen only
when both runs started the same agreed sample IDs and each run's diagnostics
show all of them graded, with none excluded or awaiting; a confirmation result
counts only when its diagnostics show every final-validation sample graded.
Compare's generic warning that coverage isn't verified doesn't override that
diagnostics evidence. When
[diagnostics are unavailable](../../shared/evidence.md#unavailable-diagnostics)
or don't show that coverage, call it unknown; the other
[compare runs](../../shared/evidence.md#compare-runs) checks still apply.
When planning, read diagnostics once on the baseline's calibration job, if one
has run, so the plan says up front whether calibration can be confirmed here.
When calibration is unknown, still recommend from the development result, even
when the unverified scores differ, and name unconfirmed calibration as the
limit beside the gain; an unknown
confirmation result leaves the gain unconfirmed, named the same way. The
person decides.
When the hold-back was declined, or not answered after it was
[recommended again](../../shared/hold-back.md), the climb can still run, but
it has no final check and no confirmation run. The calibration samples chose
the kept candidate, so they can't confirm it. Say in the plan and the final
result that any gain is unconfirmed.

Show the whole plan in a chat-only turn, as
[proposal review](../../shared/conversation.md#review-a-proposal) says, then
ask the cost question. Cover the target check, the checks that must hold, the
split between development, calibration and final-validation cases, any
confirmation threshold, the model,
the strategy, the repeats for each evaluation, the round limit, a stop rule
that ends the climb before the round limit, based on the development
[noise band](../../shared/evidence.md#noise-band-and-headroom), and the
service-work budget, with the reason for each choice the person might
change. When the person changes the plan, show the whole revised plan the same
way, with any final-check limit and how the change affects the other settings,
such as the stop rule. When the revised plan has fewer repeats than the
baseline, or either run has fewer than three, warn as
[apply and evaluate](optimization.md#apply-and-evaluate-the-accepted-plan)
says. A material change needs fresh approval under the cost
disclosure and human
approval rules. Before splitting, record the
selected IDs and group related cases.

| Round step | Work |
| --- | --- |
| Evaluate | Run the same development cases several times and review the outputs and grading |
| Proposal | Choose one change linked to the observed failure |
| Trial | Apply the agreed candidate, verify its prompt and checks, then evaluate the same development cases |
| Decision | Compare against measured variation and guard criteria, then keep or restore |
| Final validation | Evaluate the chosen result against the untouched final cases under the agreed plan. With none, run nothing more and call any gain unconfirmed |

Once the person keeps or restores a round, append it to the
[Evaluate record's runs](../../shared/evaluate-record-reading.md),
which holds the candidate's version, jobs, excluded runs and decision. Without
a current saved record, keep the same in the conversation. Report a calculation's
method, seed where applicable, inputs and sample counts.
Check proposed instructions for copied sample text or answer keys before saving.

Each round stays within its approved scope. Stop at the round limit or the
stop rule, after a failed or uncertain operation, when no useful changes
remain, or when the person asks. Resolve unknown effects before further writes
and ask before extra paid trials. End with the exact retained revision and the
evidence supporting that decision.

If a check or its grading looks wrong mid-climb, pause before the next round
and recommend taking it back to Evaluate, as
[changed checks or examples](optimization.md#changed-checks-or-examples)
says. The person decides whether to go on.

## Ordinary requested instruction edits

Honor a direct instruction-edit request, including an explicitly unmeasured
one, under normal host and service permissions. It need not become a refinement
job. Use `skills update`. Preserve the exact requested fields and the untouched
ones, using the [versioned field meanings](../../shared/cli.md).

Text the agent writes is neither human-reviewed nor a measured improvement.
Verify the saved requested and preserved fields before the next dependent
change. Never hide prompt shadowing, collateral rubric changes, failed reads
or unknown effects to continue. A broader requested edit to rubrics, samples
or files has its own supported route, and agreed work can include it.
No automatic optimization campaign or extra training job follows.

## Check a candidate

For evidence-led tuning, inspect the actual output and execution evidence and
identify an agent-controlled failure in the observed cases. One failure can
justify a proposal without a numeric score, but not a generalization or an
improvement claim. A scored comparison still needs a usable graded baseline.
A native trial without grades can support a qualified output comparison, not
invented scores. Diagnose infrastructure and missing-handler problems through the relevant
[evaluation](../../shared/evaluation-failures.md)
or [native-execution](../../shared/native-trial.md#native-execution-recovery) reads first.

Inspect environment policy, stored skill fields and relevant executed
instructions. A nonblank Prompt may shadow a newer Description.
A blank Prompt alone is not a reason to edit; the fallback depends on the path.
Keep sample inputs, rubric application, model, harness and data stable where
possible. If measurement must change, name what changed and follow
[changed checks or examples](optimization.md#changed-checks-or-examples). Don't
report the result as an instruction improvement on the old score.

Carry the agreed refinement, selected application and evaluation through
normal permissions; don't ask for approval again at each internal step. Ask
only about material new scope, cost or collateral effects, and resolve a newly
observed collateral effect with the person. If support,
freshness or authority is missing, retain the proposal and explain that
specific blocker; do not bypass the refusal through another update or
transport. After an approved save, read back the intended effective change
and the preserved rubric, knowledge and enabled fields, and check any altered
sample or rubric bindings as [compare runs](../../shared/evidence.md#compare-runs)
says before evaluating that state.

Compare and decide under
[keep, restore or review](optimization.md#keep-restore-or-review), naming
unexercised paths.

**Return:** what was proposed, what was saved and what the follow-up
showed, with one clear recommendation. Do not stop at a proposal when selected
application and reevaluation are already agreed and supported.
New scope or training spend needs a new decision.
