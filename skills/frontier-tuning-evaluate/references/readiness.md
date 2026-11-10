# Readiness and the next step

Use this for the recommendation in the
[checkpoint](review-checkpoint.md#next-step), whether or not the person reviewed
answers. The goal is that the person picks
the next step knowing what the evidence can carry and what could mislead
Optimize. Everything here is a recommendation: the person chooses, and no
recommendation removes a checkpoint choice.

## Headroom near the ceiling

Near the top of the scale, a real gain can hide inside the noise, and a high
score is often a lenient check rather than a strong answer, which Optimize
would then tune toward. Use the mean and the band from
[noise and headroom](results-review.md#noise-and-headroom), on a 0 to 1 scale,
compared as [the noise band](../../shared/evidence.md#noise-band-and-headroom)
compares the mean with 0.95. Both thresholds are to be validated.

- **At 0.9 or above.** Say how little room is left: the headroom against the
  band, and that a gain may not show above the noise.
- **At 0.95 or above.** Recommend hardening the checks first with
  **Improve the evaluation**, starting from the top scorers and perfect
  scores. Say that if they choose **Plan tuning** anyway, Optimize proposes
  speed or efficiency as the goal, which they can change. This headroom is a
  [`ceiling` item](#ready-or-not-ready) that stays beyond the checkpoint.

Give these with the recommendation. While an
[independent review](results-review.md#independent-review) holds the grades,
wait until it ends, since they reveal the mean. Skip them when the scores don't
fit the declared scale.

## Ready or not ready

Recommend **ready** or **not ready** in the checkpoint question. Not ready
means something would let Optimize report a gain that isn't real, or tune
against the wrong thing. When nothing like that applies, recommend ready, with
no unmet items; not ready is never a safe default. Typical reasons, as examples rather than a
checklist:

| Unmet item | `criterion` | What Optimize is likely to exploit |
| --- | --- | --- |
| An unresolved lenient disagreement | `lenient-disagreement` | The check that passed an answer the person rejected |
| A confirmed failure mode with no samples, from the [coverage check](eval-design.md#check-coverage) | `coverage` | Nothing measures progress on it |
| Little or nothing reviewed, including a skipped review | `review-size` | Grading nobody checked |
| No validation samples held back | `validation`, or `hold-back-declined` once the person declined one or went ahead without answering | No clean final check, so a tuned gain can't be confirmed |
| A mean at or above 0.95, near the ceiling, not agreed by the person | `ceiling` | Lenient checks, and gains inside the noise |

These two items stay in `unmet` beyond the checkpoint question:

- **Hold-back.** A hold-back item already in the record stays in `unmet` and
  counts toward not ready, even when the checkpoint question leaves it out.
  Only an agreed hold-back removes it.
- **Ceiling.** Record a `ceiling` item whenever you recommend hardening at the
  ceiling, because Optimize proposes speed or efficiency from it, and it
  counts toward not ready. Until a new baseline, only the person saying the
  score is at its ceiling drops it, not any checkpoint choice.

Each reason names the runs behind it, by job ID and sample ID, and says what
Optimize is likely to exploit. Say it once, in a sentence or two: the
checkpoint question already carries the failure groups and failure modes, and
a long question is hard to read. When the checkpoint is asked
again in the same review, as after a ranking, mention only what changed. When
the person goes ahead anyway, confirm the choice in one line and move on
without restating the reasons or calling it not ready again: the record keeps the override, and Optimize
shows the unmet items beside its gains.

## Where each choice leads

The person chooses; never move on for them.

- **Improve the evaluation** prepares the recommended correction, not paid
  work, then a new baseline. A check correction continues here with
  [rubric tuning](rubric-tuning.md), and samples with [eval design](eval-design.md).
  Examples that miss the task, or a missing tool, return to the
  `frontier-tuning-setup` skill
  ([Setup](../../frontier-tuning-setup/SKILL.md#complete-setup-for-evaluate))
  and a new confirmation.
- **Plan tuning** continues with the `frontier-tuning-optimize` skill
  ([Optimize](../../frontier-tuning-optimize/references/optimization.md)), which
  picks the lever and prepares the change. It starts no paid work.
- **Finish** keeps this version. It can lead to the `frontier-tuning-deploy`
  skill ([Deploy](../../frontier-tuning-deploy/references/deploy.md)) with its
  separate approval.
- **Pause here** preserves the reviewed results.

## When the next step can't work

Only two things stop a step, because it can't work, not because of a
recommendation:

- **No deliverable runs.** Every run is unscored, so there is nothing to
  review or hand over. Say so and offer what would produce one, such as
  fixing the broken samples, then a new run.
- **No baseline for the current rubric version.** The checks changed since
  the baseline, or the record is stale or has no `baseline`, as
  [reading the record](../../shared/evaluate-record-reading.md) describes.
  Only a paired comparison or an improvement claim stops: Plan tuning can
  still prepare a change, including when no record was saved. Say so and
  offer a new baseline.

All four choices stay.

## Record the choice

When the person picks Improve the evaluation, Plan tuning or Finish, set the
record's `readiness` [fields](../../shared/evaluate-record.md#file) in one edit
before following the choice, so Optimize starts from the decision instead of
asking again. Use the record whose `baseline.jobIds` are the reviewed jobs, with
the [file-edit rules](../../shared/evaluate-record.md#save-the-record), and leave
other records as they are. A successful edit confirms the write: never read,
check or test the record from the shell. Write nothing when this review's
save was skipped, such as with reports off, or when the reviewed jobs aren't one
saved record's baseline, such as a past run or a comparison: say the decision
lasts only for this conversation. Pause here isn't an exit, so it records
nothing and asks nothing more.

- `recommendation`, `unmet` and `headroom` as the checkpoint gave them, with
  the hold-back and `ceiling` items that
  [stay beyond the checkpoint](#ready-or-not-ready).
- `makerDecision`: `improve-evaluation`, `plan-tuning` or `finish`, or
  `ceiling-agreed` once the person says the score is at its ceiling.
- `overridden`: `true` for Plan tuning or Finish against not ready.

A later choice replaces the decision. Say "Decision recorded in
`<full path>`." once, or say why it can't be recorded. The checkpoint's answer
comes in a turn that called `ask_user`, so place that sentence as
[record writes](../../shared/evaluate-record.md#save-the-record) say, and never
ask the checkpoint again to carry it.