# Baseline: understand the current behavior

**Outcome:** reviewed answers and grading, an honest evidence summary and
one recommended next step. Use the [conversation contract](../references/conversation.md)
for status, one-at-a-time review questions and cost-acceptance buttons.

## 1. Agree and run the evaluation

When arriving from Setup, require its recorded complete-setup confirmation.
Reuse unchanged confirmed resources or a usable existing baseline. Explain the
selected examples, model, strategy and repetition count in plain language.
Recommend three repeats unless another count is agreed. State that cost is
not available and collect **Accept cost and run** through `ask_user` before
submission. An already-recorded selection covers only its exact fixed plan.

Run the agreed scope through [Evaluation](evaluation.md). Preserve every
returned ID and use `evaluate status` and
`evaluate results --samples --schema samples-v1` for the exact runs.
Keep current stage, actual status and next step visible without reciting
the whole journey. A progress request reads the existing job.

One run can reveal a case-level failure. Quantify variation only from adequate
comparable repeated evidence; respect an explicitly agreed smaller run count.
When repeated scores are identical, say so as "zero observed variation". That
does not require more spending until scores differ, or prove the agent is
reliable on all tasks.
Unread/ungraded results remain unknown. Different examples cannot be paired.

## 2. Review answers and quality checks

After a [background waiter](../references/cli.md#wait-for-an-evaluation) exits,
the results turn ends with a next step and no `ask_user`; ask the questions below
once the person replies, even when the request asked for questions upfront. When
the person asks to review an already completed run, with no waiter, and asks for a
question after the results, ask it in that turn.

Once the run is complete, start the reply with the
[results table and usage](../references/baseline-review.md), before any
summary or warning.
Then show a few failed and high-scoring examples with the actual answer and the
check's explanation. Ask separately, when not already answered:

- "Does this answer handle the request correctly?"
- "Does this quality check judge the answer fairly?"

Use the review choices in the conversation reference. Record the person's
verdict, not copied sensitive answers, in the loop context. If they are
unsure, explain the example or inspect missing evidence rather than marking
it reviewed. Inspect unchecked perfect scores before relying on them.
Keep business completion, tool outcomes and grades distinct.

## 3. Understand the result

Review the actual failures and [evidence](../references/evidence.md) before
selecting an intervention. Compare repeated matched scores with an explicit,
reproducible calculation when a quantitative claim is warranted.
Insufficient evidence is a reason to qualify the conclusion, not silently
add runs. Offer one specific additional read or paid evaluation only when
it would resolve the uncertainty; new paid work needs its own choice.

An inference/search comparison can test a specific remaining hypothesis.
It is optional, needs its own accepted scope and does not predict that
fine-tuning will help. Historical experiments are not universal admission
rules for today's task.

## 4. Recommend one change

| Observed problem | Recommend |
| --- | --- |
| A tool or required source failed | Correct that setup before treating it as an instruction or model failure |
| The check judged an answer unfairly, or examples miss the task | Revise checks/examples in Setup and establish a new baseline |
| A clear missing instruction caused the error | Show a concrete instruction edit; provider Skill refinement is a separate paid option when broader refinement is useful |
| Answers need a different execution strategy | One explained, bounded inference comparison |
| A recurring gap remains and suitable training data/model support exist | A model fine-tuning experiment with explicit training scope and follow-up comparison |
| Answers meet the agreed goal | Retain the current configuration or offer Deploy |
| Evidence is unclear | Explain what is missing; inspect it or propose one scoped way to learn more |

Use the actual severity, reviewed cases and uncertainty instead of applying
unreviewed universal failure percentages or token-ratio thresholds. Resource
use or response time can be an optimization goal when actually measured;
token usage is not price.

Present one recommendation: the observed problem, the proposed change,
why it fits and how its effect would be checked. Then use `ask_user` for the
Baseline checkpoint: **Review improvement plan**, **Keep current version**,
**Change setup**, or **Pause here**, offering only applicable choices.
Wait for that human decision even in auto mode or an already-accepted
multi-step plan. A recommendation or successful CLI command starts no next stage.

Review improvement plan enters [Optimize](improve.md) to prepare the change,
not execute paid work. Change setup returns to [Setup](define.md) and a new
confirmation. Keeping a satisfactory version can lead to [Deploy](deploy.md)
with its separate approval. Pause preserves the reviewed results.
