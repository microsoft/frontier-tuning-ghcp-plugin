# Hold back validation samples

Validation samples are the final check after tuning. Like a train/test split,
they show whether a change helps on requests that didn't shape it, so the
[Evaluate record](evaluate-record-reading.md) keeps them
out of tuning.

Recommend a hold-back before a skill's first baseline, when its latest record
has no `validationSampleIds` and no [hold-back item](evaluate-record.md#file)
the person declined, or there is no record. Every baseline then runs on
development samples only, and nothing held back is ever shown. If a skill's
baseline already ran without one, recommend it before the first edit to the
skill or its checks instead, and say as context that the comparison will be on
the N development samples left. Declining lets the baseline or edit go ahead;
record either answer in the record's `validationSampleIds`
[field](evaluate-record.md#file).

Going ahead without answering isn't a decline. Record the hold-back item with
`detail` exactly `not answered`, which readers don't count as declined, and
say you're going ahead without one in the next question or, when nothing more
is asked, the next reply, as
[record writes](evaluate-record.md#save-the-record) place it. Recommend it
again before the next baseline or edit; only the person's explicit no stops it.

Choose them so the final check stays independent and representative:

- Leave out samples used in refinement or training, or used to decide what to
  change or which candidate to keep, such as an edit's evidence or a failure
  mode's example. Being reviewed, labelled or run in a baseline doesn't by
  itself rule one out.
- Cover the main kinds of request and the failure modes that matter.
- Keep related or near-duplicate requests on one side, to prevent leakage.
- Leave enough development samples to show the failure being fixed. When too
  few would remain, say so and suggest adding samples.
- Verify membership by sample ID, not by Evaluation labels or count caps.

Name each proposed sample, why it was chosen and what stays for development.
Say why to hold any back in one sentence with both reasons from the opening
paragraph: it's the final check after tuning, and it stays out of every edit.
When you ask it as a native question on a host that hides chat sent with one,
put this proposal in the question itself.
Tables, reports, failure groups and review sets never show a held-back sample.
Run a held-back sample once, for the final check.
Development and calibration cases suit iterative follow-ups.
