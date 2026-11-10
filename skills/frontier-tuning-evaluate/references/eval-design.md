# Build an evaluation that measures the task

1. Reuse the person's goal, policy, real requests and known failures.
2. Ask about meaningful missing cases: a normal request, an exception,
   ambiguity, missing input and a boundary case.
3. Draft natural sample prompts with required inputs. Keep expected answers
   in the assessment material rather than leaking them into agent requests.
4. Write checkable criteria for actual behavior. Preserve exact owner policy.
   Check that correct uncertainty passes and unsupported claims fail.
5. Review the examples and checks with the person, then save them through
   [resource saving](../../shared/environment-operations.md#save-resources).
6. Agree the model, strategy, development sample IDs, leaving out any
   [held-back samples](../../shared/hold-back.md), and repeat count. Review
   output and grading on the first evaluation; revise faulty checks and
   re-establish the baseline.

For generated candidates, use `samples generate`. Start one requested
generation job and read its exact status. A task-local CSV
download (`samples download`) is routine transport, not another storage question; preserve unrelated
files and explicit no-storage preferences. Curate the result before
populating samples.

Use [Evidence](../../shared/evidence.md) for score interpretation and fair comparisons.
A small first run can reveal useful behavior; quantifying variability takes
repeated comparable runs.

## Check coverage

A consistent score doesn't show the right thing is measured. Samples that don't
look like the person's work, or never exercise a failure mode they care about,
let tuning improve the wrong thing. Check this lightly once failure modes are
confirmed, or when asked, and say where the samples fall short:

- For each confirmed [failure mode](failure-modes.md), list its development
  samples: its `sampleIds` that the current `baseline.sampleIds` holds,
  minus the record's `validationSampleIds`, since comparisons run only the
  current baseline's development samples. A mode kept from an earlier baseline
  whose samples are all gone is a gap. You may note held-back coverage
  separately. Name each with no development samples, or with one or two, too
  few to show a change on it.
- For one with no samples, propose two or three draft samples, drafted as
  above, so the gap has a concrete fix: write out each one as the request a
  person would send, not a description of what it could ask. For one with too
  few, offer to. Say they're saved only once the person accepts them.
- In a chat reply, ask whether these samples look like their real work, and
  invite 5 to 10 of their real requests, with why each hard one is hard. Real
  requests catch what drafted ones miss, and only they can judge this, so ask
  even when you can't see the sample text; saying the record can't show it
  isn't enough. Inside the checkpoint question, say instead that if the
  samples don't look like their work, **Improve the evaluation** starts from
  their real requests.

A changed sample set no longer compares with the current baseline, as
[compare runs](../../shared/evidence.md#compare-runs) requires, so say a new
baseline is needed before scores are compared. A gap is a
recommendation, not a block: every checkpoint choice stays.
