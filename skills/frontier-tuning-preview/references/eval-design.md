# Build an evaluation that measures the task

1. Reuse the person's goal, policy, real requests and known failures.
2. Ask about meaningful missing cases: a normal request, an exception,
   ambiguity, missing input and a boundary case.
3. Draft natural sample prompts with required inputs. Keep expected answers
   in the assessment material rather than leaking them into agent requests.
4. Write checkable criteria for actual behavior. Preserve exact owner policy.
   Check that correct uncertainty passes and unsupported claims fail.
5. Review the examples and checks with the person, then save them through
   [Authoring](authoring.md).
6. Agree model, strategy, sample IDs and repeat count. Review output and grading
   on the first evaluation; revise faulty checks and re-establish the baseline.

Choose development and final-validation cases deliberately. Group related
requests together when splitting to reduce near-duplicate leakage.
Keep final validation cases out of every refinement and training request.
Previously exposed examples remain development evidence.

Use [Evidence](evidence.md) for score interpretation and fair comparisons.
A small first run can reveal useful behavior; repeated comparable runs are
needed to quantify variability.
