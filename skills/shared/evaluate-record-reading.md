# Read the Evaluate record

Any stage that reads the [Evaluate record](evaluate-record.md) follows these
rules. They protect the claims the next step makes, not the person's choices.
Open the record with `view`, never from the shell, as
[save the record](evaluate-record.md#save-the-record) says. Look for it where
[the file](evaluate-record.md#file) says, or at a path this conversation
already showed, never by searching the home folder or other sessions' files.
When it isn't there and this conversation doesn't show why, ask with the next
question whether they saved it elsewhere; otherwise it is missing.

- **Check it is current.** Take a fresh snapshot and compare it with the
  skill's latest record. The record is current when they match and
  `baseline.rubricsReadBeforeStart` is `true`. When they differ, it is stale.
  When they match but the flag is `false`, its freshness is unverified. A
  missing, stale or unverified record, or one whose `baseline` is `null`,
  supports no paired comparison and no improvement claim. Don't take the
  latest jobs as a baseline in its place; if you show them, first check they
  ran on the skill's current version and say their checks can't be confirmed.
  If they didn't, name the version they ran on and don't present them as the
  current skill's results. Say which case applies, recommend a new baseline in
  Evaluate, and keep answering questions and drafting changes meanwhile.
- **Compare only verified runs.** A comparison or progress claim against an
  earlier run, such as Deploy's progress since the starting baseline, needs
  `rubricsReadBeforeStart: true` on that run too. Otherwise say the checks that
  graded it can't be confirmed and make no claim from it.
- **Label deltas against the recomputed band.** Only `noise.status` `measured`
  supports a [noise label](evidence.md#noise-label). Re-read the baseline's
  jobs, recompute its band and label the paired delta against that unrounded
  band. The stored `band` is rounded for showing, and a delta at the boundary
  would get the wrong label from it. Otherwise say the noise is unknown and what
  would measure it.
- **Keep validation samples out of tuning.** A sample in `validationSampleIds`
  never reaches refinement, training, a tuning round, a prompt edit or a check
  or example edit, and its answers, grades and labels are never shown as
  evidence for one. Use it only for the final check.
- **Tune only against confirmed failure modes.** A `proposed` failure mode is
  the agent's view. Only `confirmed` ones have a rank. With none confirmed,
  propose the proposed one that best fits the failures as the goal. The person
  can change it; tune against it once they agree.
- **Never read a label as approval it isn't.** An unrevised "I'm not sure" is
  not reviewed, and `agentView` is never the person's verdict.
- **Lead with an unresolved lenient disagreement.** It is the first risk to
  explain before tuning, ahead of any proposed tuning change. Recommend fixing
  that check in Evaluate, and offer to tune anyway. When
  `readiness.overridden` is `true`, or the person declined that fix in this
  conversation, name it only as a limit beside a gain. When `overridden` isn't
  `true` and only a label's `reason` or a `readiness.unmet` item's `detail`
  records an earlier session's decline, recommend the fix once now.
- **Take the hand-off as recorded.** The labels, confirmed failure modes,
  noise summary and `readiness` were settled with the person in Evaluate.
  Reuse them and don't ask again for what the record holds. That doesn't cover
  the goal: Optimize still proposes it, and the person can change it. A
  `ceiling` item or `ceiling-agreed` makes speed or efficiency the proposed goal.
- **Show unmet readiness, don't refuse on it.** Restate each `readiness.unmet`
  item and each limitation beside every gain reported against this record. A
  not-ready or overridden record still lets the person continue. When
  `overridden` is `true`, the person heard the risk and went ahead: don't
  call the work not ready again or restate the reasons. Name the unmet items
  only as limits beside a gain, except an unanswered
  [hold-back](hold-back.md) item, which is recommended again.
- **Append to `runs`.** Add each run after the last, with its own
  `rubricsReadBeforeStart`, by the [file-edit rules](evaluate-record.md#save-the-record).
  Optimize adds a candidate to a current record only once the person keeps or
  restores it: `kind: "candidate"`, the `skillVersion` or `model` it measured,
  `excluded` shaped like `baseline.excluded`, and `decision` (`kept` or
  `restored`). Never change or remove an earlier run, its provenance or the
  starting-baseline mark.
