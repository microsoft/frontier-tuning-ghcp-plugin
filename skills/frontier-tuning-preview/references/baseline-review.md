# Review a baseline at a glance

Use this once every job in the run is terminal. Read
`evaluate results "<job-id>" --samples --schema samples-v1 -o json` for each
job. While a job is still running, show its stage and actual status, such as
**Baseline · Running**, with the elapsed
time from its `createdAt` to the current UTC time in hours and minutes, as in
[progress](conversation.md#progress), and no table.

## Results table

Put this table first, after only the stage line, even when the results look
wrong; warnings come after it. Show one row per example.

| Example | Score | Grading | Tokens | Verdict |
| --- | --- | --- | --- | --- |
| Lost receipt | 0.938 (0 to 1, 93.8%) | Graded | 4,210 | Sends the missing receipt to Finance, as the check requires |

| Column | Rule |
| --- | --- |
| Example | A short name, at most five words, for the request in `execution.userQuery`. Keep the sample ID for supporting detail. |
| Score | Each rubric `score` to three decimals beside its declared `scoringScale`, written as "0 to 1" or "1 to 5", under the [scale rules](../playbooks/evaluation.md#inspect-the-result). Add a percentage only for a declared 0 to 1 scale. Flag a score outside its declared scale as a mismatch, with no percentage. Show each repeat's score. |
| Grading | **Graded**, **Not graded** or **Failed**, from the sample `status` and rubric results. A skill-mismatched, excluded or all-null example is not graded and shows "no score", never 0. |
| Tokens | The example's `execution.billingSummary.totalTokens`, summed over repeats. Absent or null `billingSummary` is "not measured". All-zero counters are a measured 0. |
| Verdict | One plain sentence on what the answer did against the check. Describe it; never quote names, addresses or other personal details from the answer. |

## What this run used

After the table, write **What this run used**. Sum each counter locally over
the measured examples of every job in the run. Names are camelCase with
`-o json` and PascalCase with `-o json-legacy`.

| Line | Source |
| --- | --- |
| Total tokens | `totalTokens`, split into `inputTokens`, `outputTokens` and cache-write `cacheCreationTokens`. Show `cacheReadTokens` as "already included in input" and never add it. |
| Tool calls | `toolInvocations` |
| Responsible AI checks | `raiChecks` |
| Infrastructure seconds | `infraSeconds` |
| Orchestrator CPU seconds | `orchestratorCpuSeconds` |
| Most tokens | The three examples with the highest `totalTokens`, highest first |
| Measured | The sentence "N of M examples measured" with digits, such as "2 of 3 examples measured" |
| Duration and jobs | Each job's `createdAt` to its `completedAt` from `evaluate status`, and the job count. Without `completedAt`, say the duration is not reported; never use `updatedAt`, which is a record update. `createdAt` moves forward on resubmission, so the duration runs from the latest submission; say so when diagnostics show a resubmission. |

Then state these limits in plain words.

- Usage includes grading and orchestration, not only the agent's answers.
- An example without usage is unmeasured, not zero. When some are unmeasured,
  write "These totals cover only the N measured examples." When none are
  measured, say so and show no totals. When all are measured, omit that sentence.
- These counters are not a price. Never convert them to money.

## Review questions

After the waiter exits, turn 1 shows the results table, What this run used, failure groups and the recommendation, then a next-step line, with no `ask_user`. Turn 2 asks the review questions and the checkpoint.
After the usage summary, ask the [review questions](../playbooks/evaluate.md#2-review-answers-and-quality-checks)
one at a time with `ask_user`, using these exact choices.

| Question | Choices |
| --- | --- |
| Does this answer handle the request correctly? | Yes, the answer is right; The answer needs changes; I'm not sure |
| Does this quality check judge the answer fairly? | Yes, the check is fair; The check needs changes; I'm not sure |

After "I'm not sure", explain the example and its check. Record no positive review.
