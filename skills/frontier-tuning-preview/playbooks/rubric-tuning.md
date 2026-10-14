# Rubric generation, refinement and calibration

**Outcome:** generated or refined quality checks, the selected checks saved and
verified, and a new measurement baseline when criteria change. This is instrument improvement,
not evidence that the agent improved.

## Session contract

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

| Contract | Requirement |
| --- | --- |
| Entry | Initial measurement design, a concrete grading defect, or an explicitly requested rubric proposal |
| Evidence | Owner policy, contrasting calibration cases, current criteria/bindings and the available grading inputs |
| Next decision | Draft, generate or refine criteria, or resolve an identity/coverage defect before changing their meaning |
| Exit | Reviewed criteria and an explicit application/instrument state; recommend the needed binding work or new baseline |

Keep the user's canonical cases. Iterate criteria against meaningful contrasts,
not only cases that already pass. Concise guidance may skip definitions of a
rubric, but it must still explain optimizer exposure and measurement changes.

Recommend a concrete check correction or **Rubric refinement** when the first evaluation shows correct
outputs failing, incorrect outputs passing, or unclear criterion applicability.
Identify those contrasting cases and the affected checks. Explain why the issue is
measurement rather than immediately proposing more search or rewriting the
skill. Name the incorrect judgment, why the correction fits, and which
contrasting outputs the follow-up will check. Use provider refinement when
it is useful rather than requiring it for an exact owner-supplied correction;
do not weaken the judgment simply to raise a score. A requested proposal can
be unmeasured, but changed criteria require a new baseline for comparisons.
Do not describe a higher score under changed criteria as improved agent behavior;
remeasure the reference and candidate under the valid instrument.
Existing-ALE classification is advisory, not a prerequisite to this proposal.

Read [authoring](../references/authoring.md),
[evidence](../references/evidence.md) and
[compatibility](../references/cli.md).

## Choose the right operation

| Intent | Supported distinction |
| --- | --- |
| Explicitly draft criteria with the owner | Honor that manual authoring request and exact supplied criteria; do not use it as the default substitute for Rubric generation |
| Generate fresh criteria from current skill instructions | Use `rubrics generate --skill-id "<skill-id>" --yes`, then read and review the saved checks |
| Improve criteria using observed cases | A requested `rubrics refine start` creates an asynchronous proposal job with material scope/spend understood |
| Inspect progress or output | Ordinary reads: `rubrics refine list`, `rubrics refine status`, `rubrics refine detail` |
| Apply selected checks to an existing skill | Use the matching generation handoff or `rubrics refine apply`, then verify; a proposed body is not saved state |

## Generate quality checks from the actual instructions

Read the current saved instructions and checks before generation. The CLI's
public generator uses the saved skill. Explain that generation incurs provider
work and can realign its stored rubric set, then collect the shared
[cost-acceptance choice](../references/conversation.md#cost-acceptance).
This gate also covers a refinement job; approval of edited check wording
alone does not authorize a paid job.

Run `rubrics generate --skill-id "<skill-id>" --yes` with explicit `-e` and
read back with `rubrics list --skill-id "<skill-id>"`. Preserve the original
checks for review, inspect the actual generated content and enabled states,
and reconcile partial or unknown results before considering another generation.

Use `rubrics update` or `rubrics upsert` for exact approved corrections.
Retain instructions and other unrelated fields. A changed instrument requires
a fresh baseline. Carry an agreed generate/refine-and-evaluate scope through
its necessary technical steps without adding another generation.

## Review one rubric refinement

Read an identified run with `skills refine status "<refinement-id>"` and
`skills refine detail "<refinement-id>"`, then present the proposal in chat.
Completion leaves application as a separate decision.

1. Inspect the exact skill, its current rubric names/criteria/scales and the
   actual graded rubric snapshots. Identify the defect with contrasting
   cases: an unsupported assertion that passed, correct uncertainty that failed,
   unclear applicability, or a criterion rewarding a virtualized write.
2. State what the criterion should measure and what it must not measure.
   Preserve task policy and separate controllable behavior, tool outcomes and
   execution completeness. Do not weaken a rubric merely to raise the score.
3. Select approved development/calibration cases. The current public refiner consumes Training examples.
Pass explicit `--sample-id` values.
   Both refinements accept an optional positive `limit`.
   The cap applies after scoping; omission keeps the documented default of 10,
   not an observed count. Requested IDs stay intact and do not prove
   semantic independence or exact materialized membership. Keep final validation
   samples out of every earlier skill/rubric refinement and training step.
4. Reuse the agreed proposal scope and spend; explain a new material choice only
   when one remains. Start `skills refine start --mode rubrics`
   with `--skill-id` and the approved Training sample IDs, and follow the
   [Light detail/application recipe](tuning-flows.md#light-reviewed-samples-refined-instructions-harder-checks).
   Continue selected application and reevaluation
   when they are already part of the agreed task; no unsolicited extra job follows.
5. Preserve the actual refinement ID and execution outcome internally. An empty/lost start
   response is unresolved.
   Inspect the first history page or a known ID; never replay the start.
6. Read `skills refine status`, then `skills refine detail`. A `NotFound` or
   not-finished note is not an empty completed proposal. A list page is
   not exhaustive history. Keep the source/read time and proposal identity.
   When `LastModifiedDateTime` is unchanged, report "no progress reported for N min"
   without calling the job stopped.
   A Finished detail with no rubrics proposed no change: nothing to apply.
7. Review every checklist, scale, red flag and applicability change against
   owner policy and calibration cases. Show added/removed/changed criteria.
   Refiner validation scores are internal review evidence, not independent
   evaluation of the business agent; null or 0.0/0.0 scores mean the proposal
   has no validation evidence, so say so. Flag checks that require tools
   unavailable to the skill/environment or contradict the skill's own rules.
   A provider `Source: "user_authored"` on a refinement-written check is not
   human authorship; label such checks as refinement-proposed.
8. Inspect and apply the exact selected rubric proposal with
   `skills refine apply "<refinement-id>" --skill-id "<skill-id>" --yes`.
   For a run started in rubrics mode, it replaces the whole
   rubric set; CLI 1.0.14 has no partial apply and no rollback command, so
   keep the original checks for a manual restore. A 404 can mean a run from the
   superseded refinement API, which apply cannot see.
   A rubric-only change must not silently replace instructions. Send it once
   and verify its actual result.
   If support, freshness or authority is missing, retain the proposal and
   explain that specific blocker; do not evade an actual effect refusal with
   another update or transport.
9. After application, read back the skill's checks and compare them with the
   intended criteria. Public samples reference one skill; the run's returned
   grading snapshots establish the criteria actually measured.
   Establish the new instrument and run an
   approved baseline under it. Old grades remain measurements under the old
   instrument. If remeasurement or equivalent coverage is unavailable, show
   separate results without a delta.

Do not assume every changed rubric ID means lost criteria, or that matching
names/checklists establish the mapping the grader consumed. The current
population reader does not certify or repair that complete mapping. Expose
required synchronization as a capability gap when no supported path exists.

**Return:** proposed, observed and applied state separately, with one next
recommendation. No automatic criterion deployment or old-score comparison.
Another refinement must already be an exact authorized fixed step or receive
its own new scope/spend decision; it is never inferred from a result.
