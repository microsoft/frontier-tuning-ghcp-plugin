# Rubric generation, refinement and calibration

**Outcome:** generated or refined rubrics, the selected rubrics saved and
verified, and a new measurement baseline when criteria change. This improves
the grading; it is not evidence that the agent improved.

Keep the user's canonical cases. Iterate criteria against meaningful contrasts,
not only cases that already pass. However brief the explanation, say which cases
the refiner will see and how the measurement changes.

Recommend a concrete check correction or **Rubric refinement** when the first evaluation shows correct
outputs failing, incorrect outputs passing, or unclear criterion applicability.
Identify those contrasting cases and the affected checks. Explain why the issue
lies in measurement, rather than proposing more search or a skill rewrite
right away.
Name the incorrect judgment, why the correction fits, and which
contrasting outputs the follow-up will check. Use provider refinement when
it helps, but don't require it for an exact owner-supplied correction. Do not
weaken the judgment just to raise a score. A requested proposal can
be unmeasured, but changed criteria require a new baseline for comparisons.
Do not describe a higher score under changed criteria as improved agent behavior;
remeasure the reference and candidate under the new criteria.
Before a check edit while no hold-back is agreed or explicitly declined,
recommend the [hold-back](../../shared/hold-back.md) when one is due.

Keep the critique light: fix what a disagreement or confirmed
[failure mode](failure-modes.md) shows, not checks nobody questioned. When
generated checks look weak in general, say so and suggest reporting it to the
Frontier Tuning team instead of working around the generator.

## One edit per problem

- **One failure mode or grading disagreement per edit.** A disagreement goes
  either way: a wrong answer graded too high, or a correct answer marked down.
  A bundled edit hides which change fixed what, and the next baseline can't
  attribute a score change to it. Propose other problems as separate edits.
- **Show the edit as a diff beside the disagreement behind it:** the job and
  sample IDs, or the calibration case, the person's verdict and reason, the
  grade and grader reasoning, then the whole check before and after, unchanged
  items included. When the edit would stop the check catching a failure mode
  the person confirmed, start the proposal by naming that failure mode, saying
  they confirmed it and naming any tuning change built on it. They still
  decide.
- **Each check item tests one observable thing** in the answer or its tool
  calls, such as "Names who approves the exception", not "Handles exceptions
  well". Give each item one requirement in one sentence; put a fallback in its
  own item.
- **Use development evidence only**, as
  [reading the record](../../shared/evaluate-record-reading.md) requires. When
  the only evidence is a held-back sample, say so, draft no edit from it, and
  ask for a development example instead.

The person accepts or rewrites each edit through
[proposal review](../../shared/conversation.md#review-a-proposal).

## Apply an edit

An applied edit changes what every later score measures, so it resets the
baseline. Apply it only after the person's explicit go-ahead, asked with
`ask_user` in a question that says applying resets the baseline, with choices
such as **Apply this edit**, **Change the edit** and **Not now**. Accepting the
edit's wording is not that go-ahead.

The changed checks are a new
[rubric version](../../shared/evaluate-record.md#rubric-version). Say a new
baseline is needed, and recommend one with the same development samples, model,
strategy and repeats, so only the checks differ. Say it
will be saved as the next rubric version while the previous record stays as
the history of its version. Claim no uplift across the two versions.

Read [resource saving](../../shared/environment-operations.md#save-resources),
[evidence](../../shared/evidence.md) and
[compatibility](../../shared/cli.md).

## Choose the right operation

| Intent | Supported distinction |
| --- | --- |
| Prepare rubrics without a chosen authoring approach | Follow [conversation](../../shared/conversation.md#guide-the-conversation) for supplied criteria or service-backed drafting, and the [generation procedure](#generate-rubrics-from-the-actual-instructions) for its write effects. Missing saved rubrics do not imply a generation request |
| Supply or develop criteria with the user | Use their material and preserve exact accepted criteria |
| Generate fresh criteria from current skill instructions | Use `rubrics generate --skill-id "<skill-id>" --yes`, then read and review the saved checks |
| Improve criteria using observed cases | A requested `rubrics refine start` creates an asynchronous proposal job once its material scope and spend are understood |
| Inspect progress or output | Ordinary reads: `rubrics refine list`, `rubrics refine status`, `rubrics refine detail` |
| Apply selected checks to an existing skill | Use the matching generation handoff or `rubrics refine apply`, then verify; a proposed body is not saved state |

## Generate rubrics from the actual instructions

Read the current saved instructions and checks before generation. The CLI's
public generator uses the saved skill. Explain that generation incurs provider
work and can realign its stored rubric set. Agree on generation and its write
effect before running; review the resulting content separately.
Generation replaces existing checks as
soon as it runs, so regenerating them also needs the go-ahead in
[apply an edit](#apply-an-edit) first.

Run `rubrics generate --skill-id "<skill-id>" --yes` with explicit `-e` and
read back with `rubrics list --skill-id "<skill-id>"`. Preserve the original
checks for review, inspect the actual generated content and enabled states,
and reconcile partial or unknown results before considering another generation.

Use `rubrics update` or `rubrics upsert` for exact approved corrections, as
[rubric edits](../../shared/environment-operations.md#rubric-edits) describes.
Retain instructions and other unrelated fields. A saved change to the enabled
checks, including an importance change or enabling or disabling a check, is a
new [rubric version](../../shared/evaluate-record.md#rubric-version) and needs
a fresh baseline. When the agreed scope is to generate or refine checks and
then evaluate, carry it through its necessary technical steps without adding
another generation, but write changed checks only after the go-ahead in
[apply an edit](#apply-an-edit).

## Review one rubric refinement

Read an identified run with `skills refine status "<refinement-id>"` and
`skills refine detail "<refinement-id>"`, then present the proposal in chat.
Applying a completed proposal is a separate decision.

1. Inspect the exact skill, its current rubric names, criteria and scales, and the
   actual graded rubric snapshots. Identify the defect with contrasting
   cases: an unsupported assertion that passed, correct uncertainty that failed,
   unclear applicability, or a criterion rewarding a virtualized write.
2. State what the criterion should measure and what it must not measure.
   Preserve task policy and separate controllable behavior, tool outcomes and
   execution completeness. Do not weaken a rubric just to raise the score.
3. Select approved development and calibration cases. The current public refiner consumes Training examples.
   Pass explicit `--sample-id` values, and review the
   [sample cap](../../shared/cli.md#common-operations), explicit or default,
   before spending. Requested IDs do not prove semantic independence. Keep
   [validation samples](../../shared/evaluate-record-reading.md) out, as the
   [hold-back](../../shared/hold-back.md) says.
4. Reuse the agreed proposal scope and spend; explain a new material choice only
   when one remains. Start `skills refine start --mode rubrics`
   with `--skill-id` and the approved Training sample IDs.
   When applying the selection and reevaluating are already part of the agreed
   task, continue with them after the go-ahead in [apply an edit](#apply-an-edit);
   an agreed plan doesn't replace it. Start no extra job the person didn't ask for.
5. Preserve the actual refinement ID and execution outcome internally. An empty or lost start
   response is unresolved.
   Inspect the first history page or a known ID; never replay the start.
6. Read `skills refine status`, then `skills refine detail`. A `NotFound` or
   not-finished note is not an empty completed proposal. A list page is
   not exhaustive history. Keep the source, read time and proposal identity.
   When `LastModifiedDateTime` is unchanged, report "no progress reported for N min"
   without calling the job stopped.
   A Finished detail with no rubrics proposed no change, so there is nothing to apply.
7. Review every checklist, scale, red flag and applicability change against
   owner policy and calibration cases. Show added, removed and changed criteria.
   Show each change as an edit beside the disagreement it addresses.
   Refiner validation scores are internal review evidence, not an independent
   evaluation of the business agent. Missing scores are null, or 0.0/0.0 without per-sample deltas;
   say so. Flag checks that require tools
   unavailable to the skill or environment, or that contradict the skill's own rules.
   A provider `Source: "user_authored"` on a refinement-written check is not
   human authorship; label such checks as refinement-proposed.
8. After the go-ahead in [apply an edit](#apply-an-edit), apply the exact
   selected rubric proposal with
   `skills refine apply "<refinement-id>" --skill-id "<skill-id>" --yes`,
   only when it changes one problem's checks; otherwise offer each change as
   its own edit through `rubrics update`.
   Keep the original checks for a manual restore. The
   [apply row](../../shared/cli.md#common-operations) says what apply replaces
   and what it cannot undo.
   A rubric-only change must not silently replace instructions. Send it once
   and verify its actual result.
   If support, freshness or authority is missing, retain the proposal and
   explain that specific blocker. When the service refuses the effect, do not
   get around the refusal with another update or transport.
9. After applying, read back the skill's checks and compare them with the
   intended criteria. Public samples reference one skill; the run's returned
   grading snapshots show which criteria it measured.
   Treat the applied checks as a new
   [rubric version](../../shared/evaluate-record.md#rubric-version) and run an
   approved baseline under it. Old grades remain measurements under the previous
   version. If you can't remeasure or get equivalent coverage, show
   separate results without a delta.

Do not assume every changed rubric ID means lost criteria, or that matching
names or checklists establish the mapping the grader consumed. The current
population reader does not certify or repair that complete mapping. When
synchronization is required and no supported path exists, report it as a
capability gap.

**Return:** proposed, observed and applied state separately, with one next
recommendation. Never apply changed criteria automatically or compare scores
across rubric versions.
Another refinement must already be an exact authorized fixed step or receive
its own new scope and spend decision; never infer one from a result.
