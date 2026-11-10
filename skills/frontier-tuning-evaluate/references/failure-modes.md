# Failure modes

Failure modes are what Optimize tunes against: what the agent gets wrong, named
from real answers and tool calls. The [failure groups](results-review.md#failure-groups)
stay as run-health triage, saying whether a tool, the grading or the answer
needs attention first. Find failure modes in the results turn, with the
failure groups and before the report and record are saved. While an
[independent review](results-review.md#independent-review) holds the grades,
find them after its review questions instead, because the notes use the checks'
reasoning.

## Notes

Write notes on the failing runs as [failure notes](../../shared/failure-notes.md)
says. When a note needs the full steps, offer [a fresh run](inspect-example.md):
it acts for real.

A run with no usable score or answer stays in the failure groups only.

## Group them

Group notes that share a cause into a handful of failure modes. Each has a
short `name`, a `description` of what goes wrong, its `exampleRuns` by job and
sample, its `sampleIds` and `toImprove`: what needs to change, in plain words.
`sampleIds` are every baseline sample whose request exercises it, not only
those that failed. One example run is enough to
name a failure mode; say it's one run, since a single run shows a failure, not
how often it happens.

Every grouped failure mode is `proposed` and `addedBy: agent`: your view until
the Maker confirms it. Order them by your view of their impact, and say that
order is a suggestion. The recommendation still follows the failure groups; it
names the failure mode it targets.

## Confirm, rank and add

The Maker's confirmation turns your view into a tuning target, and Optimize
tunes only confirmed ones. Show the proposed failure modes, each with its
example runs, what to improve and the notes' tool-message limitation, right
after the failure groups and wherever they go: in the
[checkpoint question](review-checkpoint.md#next-step) as its bounded summary,
because the host hides chat there, or in chat when the groups are shown there.
The complete notes go in the report, or, when no saved report holds them, in turns
of their own before the checkpoint, as [the checkpoint](review-checkpoint.md#next-step)
says. The Maker needs the evidence to judge your reading. Ask them to confirm, reorder or add failure
modes by replying in their own words. Their four next-step choices stay.

The record is saved before that question, so it first holds them as proposed.
When the Maker replies with a ranking or a new failure mode, change only the
record's `failureModes` as [the record](../../shared/evaluate-record.md#save-the-record)
says, never the saved report, and confirm the change in one sentence:

- The ones they confirm become `confirmed`, ranked in their order.
- One they add is `addedBy: maker`, `confirmed` and ranked where they put it,
  with `exampleRuns` from any runs they name and its `sampleIds`.
- One they reject is removed. One they don't mention keeps its saved status.
- Put a mode at the position they name, such as "third". Confirmed ones they
  don't mention keep their saved order around it. When they give an order
  without positions, theirs come first, then the earlier confirmed ones.
- Renumber the ranks of every confirmed one from 1 with no gaps.

Then ask the checkpoint again, with the
[coverage check](eval-design.md#check-coverage) of the confirmed ones in that
question, since the host hides chat there.

When no record was saved, keep their ranking in the conversation and say in
the checkpoint that it isn't saved, and why.

Choosing a next step without confirming leaves them proposed, including
**Plan tuning**: a choice is not a confirmation. With nothing confirmed, say
which failure mode the recommendation targets and its
[coverage](eval-design.md#check-coverage), so the plan knows whether the
samples can show the change. Optimize then proposes the goal, as
[reading the record](../../shared/evaluate-record-reading.md) says. When no failure mode
was recommended, say there is no failure-mode target. Then continue the
hand-off.

## A question about one run

When the person asks why one run failed, write the note for that run only, as
[failure notes](../../shared/failure-notes.md) describes: its job and sample ID, what it showed apart from
your reading, and whether it relies on tool messages. Run no grouping pass over
the rest and ask no review questions, so pending review state is kept. If that
run's grade is still held for review, the note reveals the check's reasoning,
so record a later verdict on it as given after seeing the grade.
