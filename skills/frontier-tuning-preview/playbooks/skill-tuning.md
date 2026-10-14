# Skill refinement, selected application and reevaluation

**Outcome:** a skill-refinement proposal, the selected changes saved and verified,
and a qualified follow-up result, or a specific blocker at the unfinished step.
Preserve the accepted configuration when the
task requires it; do not imply that an in-place edit preserves a baseline.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | A specific agent-controlled failure or a requested instruction experiment; initial drafting routes to Preparation |
| Evidence | Current stored/effective instructions and a supported change path; performance comparisons also need a usable baseline, affected cases and fixed measurement |
| Next decision | Use Skill refinement for the observed failure, review selected changes and measure them; honor an explicit ordinary edit request |
| Exit | Verified selected application and follow-up evidence, or a clearly identified unfinished step; no automatic escalation |

Read [the evidence contract](../references/evidence.md) and
[authoring](../references/authoring.md).
The [CLI field contract](../references/cli.md) matters before an edit:
`--prompt` changes instructions and `--description` changes picker text.

## Manual instruction change or refinement job

For a clear missing instruction, show a direct edit and explain how the next
evaluation will check it. For broader recurring failures, recommend **Skill
refinement** with its proposal, selected apply, verify and reevaluate workflow.
Explain the actual difference rather than forcing every correction into a
paid refinement job. Use supported [refinement operations](../references/cli.md).
The [cost-acceptance choice](../references/conversation.md#cost-acceptance)
precedes provider refinement and any paid comparison, even when the person
has already approved the wording of an instruction change.

When the first trial or evaluation's response skips or misinterprets the intended procedure,
propose a concrete correction or case-scoped Skill refinement
and identify the failed case/check it could improve. Explain why that change
fits the cause; the next comparable evaluation must test
the expected improvement under unchanged grading. A user-requested
instruction experiment need not wait for a scored baseline; label its expected
benefit as an unmeasured hypothesis, not a first-result-based recommendation.
Keep rubric tuning separate if the judgments are wrong.
Existing ALEs need no Nebula creation record or development label for this path;
protected and unread-classification advisories do not replace actual approval.

Both routes produce a candidate, not automatic improvement. A skill-refinement
job is a provider optimization request; it is separate from editing instructions
in chat, from harness inference strategies, and from model-weight training.

After reviewing the exact skill and agreed development/calibration samples, the
proposal uses `skills refine start --skill-id "<skill-id>" --mode instruction`
with a repeated `--sample-id` for each approved **Training** case.
Preserve exact saved sample roles and associations; a saved role is not service eligibility ([refinement contract](../references/cli.md)).
Do not silently expose unrelated cases to an optimizer. Keep final validation samples out of
every earlier skill/rubric refinement and training step. A provider Evaluation
role alone does not make a sample an untouched final holdout.

`skills refine start` accepts an explicit positive
`limit`. The cap applies after the approved skill/sample-ID scope;
all requested IDs stay intact, but effective membership is not guaranteed.
Omission keeps the documented default of 10, not an observed count. Review
the chosen cap before spend.

Preserve the returned refinement ID. Read `skills refine status "<refinement-id>"`
and `skills refine detail "<refinement-id>"`. Read one history page only when needed, or status/detail
with the exact `refinementId`. A lost or empty start response is unresolved,
not permission to re-run it. A not-finished/NotFound note is not an empty finished proposal.
Refinements publish no stage detail: while Running, report "no progress
reported for N min" from the read time and `LastModifiedDateTime`, never a
stopped job. A Finished detail with no `Prompt`, `ValidationScores` 0.0/0.0
without `PerSampleDeltas` and empty failure clusters proposed no instruction
change: say "Finished — no change proposed", nothing to apply, not a ready
proposal. Another refinement is a new billable run and the person's choice.

Present progress and the completed proposal in chat. Apply only the reviewed
run, then read back the exact skill.

Detail may contain a skill definition **and** revised rubrics. Review them as
separate changes, including prompt/description shadowing and any knowledge
changes. Its `SkillDefinition.Tools` can list platform tools:
`skills refine apply` maps only Name,
Description, Prompt and Knowledge, so it applies none of them, and never add
them by another route. The refiner's validation score or failure analysis is not an independent
post-application agent evaluation. Follow the exact-ID selected
application and read-back steps in [Light](tuning-flows.md#light-reviewed-samples-refined-instructions-harder-checks).
Choose `--mode instruction`, `rubrics` or `both` when starting the run.
Application uses that complete mode: send
`skills refine apply "<refinement-id>" --skill-id "<skill-id>" --yes` once
after approval, then verify the changed and preserved fields.
CLI 1.0.14 applies the whole run, with no partial apply and no rollback
command, so capture the current skill first; restoring it by hand is the only
way back. Apply cannot see a run started through the superseded refinement API
and returns 404 for it; a new run is the person's choice.
A proposal or handoff is not saved state. Never reconstruct a generic update or
switch transports to evade a refused application.

When historical definitions are needed, use the exact skill/configuration
[archive read operations](../references/cli.md). Treat an empty result as
ambiguous because a missing version can read as empty.
Archive availability does not prove which version a run used or authorize
rollback, isolation or adoption.

Use [Rubric tuning](rubric-tuning.md) whenever criteria change; this requires a
new measurement baseline rather than an instruction-only delta.

## Ordinary requested instruction edits

Honor a direct instruction-edit request, including an explicitly unmeasured
one, under normal host/service permissions. It need not become a refinement
job. Use `skills update`. Preserve exact requested and untouched fields,
using the [versioned field meanings](../references/cli.md).

Agent-authored text is not human-reviewed or measured improvement. Verify the
saved requested/preserved fields before the next dependent change. Prompt
shadowing, collateral rubric changes, failed reads and unknown effects must
not be hidden to continue. A broader requested rubric/sample/file edit has
its own supported route; it is not categorically excluded from agreed work.
No automatic optimization campaign or extra training job follows.

## Evaluate one candidate

1. For evidence-led tuning, inspect actual output and execution evidence. Identify an
   agent-controlled failure in the observed case(s); one can justify a proposal
   without a numeric score, not a generalization or improvement claim.
   A scored comparison still needs a usable graded baseline. A native trial
   without grades can support a qualified output comparison, not invented scores.
   Infrastructure and missing-handler problems go to Troubleshooting first.
2. Inspect environment policy, stored skill fields and relevant executed
   instructions. A newer Description may be shadowed by a nonblank Prompt.
   Blank Prompt alone is not a reason to edit; fallback depends on the path.
3. Propose one bounded Skill refinement, its rationale and predicted
   behavior. Keep sample inputs, rubric application, model, harness and data
   stable where possible. If measurement must change, call it a new instrument,
   not an instruction improvement on the old score.
4. When preserving the accepted configuration is required, establish a
   supported isolation mechanism before applying a candidate.
   If preserving the accepted configuration is required and cannot be
   established, explain that limitation. A separately requested supported
   in-place edit can instead proceed after its impact is reviewed; it does not
   preserve a baseline or establish improvement.
5. Carry the agreed refinement, selected application and evaluation through normal permissions;
   ask only about material new scope, cost or collateral effects.
   Agent-authored revisions are not human-reviewed merely
   because authoring was requested; no new search campaign is implied.
6. Read the proposal, preview its selected application and use the supported
   handoff. Resolve a newly observed collateral effect with the person, not a
   repeated approval for each internal step. If support, freshness or authority
   is missing, retain the proposal and explain that specific blocker; do not
   bypass the refusal through another update or transport.
7. After an approved supported save, read back the intended effective change
   and preserved rubric/knowledge/enabled fields. Apply
   [change impact](../references/evidence.md) to any altered sample/rubric
   bindings before evaluating that state.
   A refinement's own predicted score is not measured improvement.
8. Compare under the established instrument. Explain regressions and
   unexercised paths. Recommend keep/reject/more evidence in chat.
9. Adoption requires an explicit decision and a supported provider action
   ([adopt and use](improve.md#3-adopt-and-use-or-loop-back)).

**Return:** what was proposed, what was actually saved and what the follow-up
showed, with one clear recommendation. Do not stop at a proposal when selected
application and reevaluation are already agreed and supported.
New scope or training spend needs a new decision.
