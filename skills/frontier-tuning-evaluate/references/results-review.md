# Explain the results

Use this once every job in the run is terminal. For each job, read
`evaluate results "<job-id>" --samples --schema samples-v1` and
`evaluate diagnostics "<job-id>"` in the CLI
[invocation form](../../shared/cli.md#invocation). While a job is still
running, report it as
[progress](../../shared/conversation.md#progress) describes, with no table.
The person's review and the next step are in
[review checkpoint](review-checkpoint.md).

## Results turn

Start with the stage line, which also summarizes the run from the status
already read: `baseModelName`, `harnessStrategyType`, the number of examples
in the results, the overall score unless any run is
[unscored](read-results.md#unscored-runs), and duration. With an unscored run,
no job's score goes in the stage line; the [unscored line](#results-table)
gives a mean computed locally instead.
Then make these easy to see:

- **Scores.** The [results table](#results-table), with every returned score.
- **Coverage.** Examples evaluated and graded, and repeats. A finished job is
  not evidence of quality or reliability. An aggregate such as 0.953 is a
  mean grade, not a 95.3% success rate.
- **Findings.** What worked and what failed, tied to examples, and why it
  matters. Explain the scores rather than repeat them. Show the
  [failure groups](#failure-groups), proposed [failure modes](failure-modes.md)
  and one recommendation from [Next step](review-checkpoint.md#next-step).
- **Material limitations.** Missing grades, unknown or mismatched scales,
  unscored runs, unread evidence and [Noise and headroom](#noise-and-headroom).
  Never invent a percentage, a confidence or a cause.
- **Cost.** The [Cost](#cost) line, even when nobody asked about usage.

Usage, run health, formulas and identifiers go in the
[full report](full-report.md), and in chat on request or when one explains a
finding, [What this run used](#what-this-run-used) in full when asked.

For a baseline, show the
[Evaluate record](../../shared/evaluate-record.md#show-in-the-results-turn)
block. Then name the [full report](full-report.md) file, unless reports are off
for the session. End with the
choices in plain words and no question, which would hide the reply: a complete
answer, a review, more detail or the next step. Offer a review when judgment
would help, never as a required first step. After a [background waiter](../../shared/cli.md#wait-for-an-evaluation)
exits, use the status it printed and do not call `evaluate status` again in
that turn.

### Independent review

When the person asks, before the results, to judge answers before their
grades, hold the grade of each example they will judge until their verdict on
it; its agreement question then shows it, in the order
[review questions](review-checkpoint.md#review-questions) gives. Still show
the [results table](#results-table) with all five columns. A table of requests
and answers does not replace it. Each held example's Score
and Verdict cells say "held for your review" with no
number or reasoning, but still flag "declared scale not reported" or a
mismatch. Hold the groups, findings, **Unexplained zeros** entries and mean that would reveal them, and
save the report after the review questions. Asking for grades or skipping the review
releases them and the report; unanswered examples stay not reviewed.

## Results table

When any run is refused, failed or ungraded, as
[unscored runs](../../shared/evidence.md#unscored-runs) defines, explain them before
any score, in one line between the stage line and the table. Give how many
runs are unscored and how many of each kind, using the words refused, failed
and ungraded. Say they are left out of the mean, not counted as 0. Name each
**likely broken** sample, as [read results](read-results.md#unscored-runs) says. End with the mean over the graded runs, labelled computed locally, with
its counts and method as [the noise band](../../shared/evidence.md#noise-band-and-headroom)
asks of local means, one per repeat group when there is more than one. A group
with 0 graded runs says so and that its mean is not measured. Call
it a mean, not the overall score, which stays each job's `OverallScore` as
[read results](read-results.md#inspect-the-result) keeps it. Omit the line when every run is graded. For example: **Unscored:** 5
of 12 runs, 3 refused, 1 failed, 1 ungraded, left out of the mean, not counted
as 0. "Book a dinner table" was refused in all 3 repeats as off-task, so it's likely broken; Improve the evaluation can replace it. Mean
0.704 over the 7 graded runs, computed locally as the mean of their scores.

When a check's 0 is left out of the local means as
[unscored runs](../../shared/evidence.md#unscored-runs) says, such as a
hardware check on a password request, add one **Unexplained zeros** line
after any **Unscored** line, before the table. Name each sample and check, say
the 0 came with no grader reasoning, so the check may not apply to that
example, and say the noise band and per-example comparisons leave it out. The
overall score stays the service's figure as returned. Say whether that figure
counts those zeros only when the returned evidence shows it. For example:
**Unexplained zeros:** the Hardware check returned 0 with no grader reasoning
on "Reset my password" in all 3 repeats, so it may not apply there. The noise
band and per-example comparisons leave it out.

Show one row per example.

| Example | Score | Grading | Tokens | Verdict |
| --- | --- | --- | --- | --- |
| Lost receipt | 0.938 (0 to 1, 93.8%) | Graded | 4,210 | Sends the receipt |

| Column | Rule |
| --- | --- |
| Example | A short name, at most five words, for the request in `execution.userQuery`. Keep the sample ID for supporting detail. |
| Score | Each rubric `score` to three decimals beside its declared `scoringScale` ("0 to 1" or "1 to 5"), or "declared scale not reported", under [scale fit](../../shared/evidence.md#scale-fit). Show each repeat's score. A check's 0 on the **Unexplained zeros** line shows as returned, marked "no grader reasoning". |
| Grading | **Graded**, **Not graded** or **Failed**, from the sample `status` and rubric results. A refused, failed or ungraded run shows "no score". |
| Tokens | The example's `execution.billingSummary.totalTokens`, summed over repeats. Absent or null `billingSummary` is "not measured". All-zero counters are a measured 0. |
| Verdict | One plain sentence on what the answer did against the check. It is the grader's result in your words, not a human judgment. Describe it; never quote names, addresses or other personal details from the answer. |

## What this run used

When shown, write **What this run used**, one line per row below, in order.
Sum each counter locally over the measured examples of every job in the run.

| Line | Source |
| --- | --- |
| Total tokens | `totalTokens`, split into `inputTokens`, `outputTokens` and cache-write `cacheCreationTokens`. Show `cacheReadTokens` as "already included in input" and never add it. |
| Tool calls | `toolInvocations` |
| Responsible AI checks | `raiChecks` |
| Infrastructure seconds | `infraSeconds` |
| Orchestrator CPU seconds | `orchestratorCpuSeconds` |
| Most tokens | The three examples with the highest `totalTokens`, highest first |
| Measured | The sentence "N of M examples measured" with digits, such as "2 of 3 examples measured" |
| Duration and jobs | The job count and each job's minutes from `createdAt` to `completedAt` in `evaluate status`, such as "1 job, 14 min". Without `completedAt`, say the duration is not reported. Say it runs from the latest submission, as [elapsed time](../../shared/evidence.md#elapsed-time) explains. |

Then state these limits.

- Usage can include grading and orchestration, not only the answers.
- An example without usage is unmeasured, not zero. When some are unmeasured,
  write "These totals cover only the N measured examples." When none are
  measured, say so and show no totals. When all are measured, omit that sentence.
- The [Cost](#cost) line covers cost.

Last, write one **Run health** line, labelled run-level, from diagnostics:
the `resultsSoFar.scoreDistribution` min, max, mean, p50 and p90;
`reliability.toolCalls` succeeded of total and `averageLatencyMs`; each skill's
`triggerRate`; `progressSignals` retries and resubmissions; failed stage
attempts; and the `issues` count. No latency is per example. When diagnostics
fail, say they are not available and show none; never invent a value.

## Cost

The service returns usage counters, not a price or currency, so cost is not
available. Write one **Cost** line that says so and names the work the
evaluation covered. Give the examples and the repeats, and the models when
`--per-model` ran more than one. You may add the
[runs](../../shared/evidence.md#unscored-runs) the results returned, graded or
not, and the job count. For example, with the evaluation's own counts:
**Cost:** not available, because the service returns no price. The evaluation
ran 5 examples × 3 repeats, 15 runs in 3 jobs.

Never write a zero, free, estimated or converted amount. When an
[authoritative source](../../shared/evidence.md) gives a price, the Cost line
shows it instead, with its currency, the source and the work it covers.

## Noise and headroom

In the results turn, write **Noise and headroom** from the jobs already read,
computed as [the noise band](../../shared/evidence.md#noise-band-and-headroom) defines.
Do not call `evaluate compare`. Do not start a run from this paragraph.
When one repeat leaves headroom Unknown and the scores fit the declared
scale, you may recommend more repeats of that same group in this paragraph.
When the scores do not fit the declared scale, recommend confirming the
score units, not more repeats. Do not
call `ask_user` from this paragraph; that call hides the paragraph.

When the jobs form one group, start the paragraph with `**Noise and headroom.**`
When they form more than one, write one paragraph per group, starting
`**Noise and headroom (<subject>).**` with that group's model or candidate-set
name. Keep each group's facts in that paragraph.

Wording is free; include those facts. Use **Headroom Yes**, **Headroom No** or **Headroom Unknown**. When headroom is No, say that tuning gains may not be detectable above noise. No headroom label or unmeasured band removes, hides or withholds a choice.

Print the band, `n`, `r`, `s`, the mean and the scale maximum in digits, never words, wherever [the noise band](../../shared/evidence.md#noise-band-and-headroom) gives them for the case; the band, `s` and the mean to three decimals. When every one of the `n` examples is held for an independent review, write "held for your review" in place of the mean, because it would reveal their grades. State the method beside a measured band, as
the noise band words it, and never beside an unmeasured one.

The one-repeat and zero-variation lines still start with that group's heading.

## Failure groups

An example passes when it is graded, no tool or source failed for it, its check
accepts the answer, and no review answer says it needs changes. Put each other
example in the first group that fits. Before grouping a low score, test each
claim in the check's reasoning against the recorded answer.

| Group | Fits when |
| --- | --- |
| Not graded | No usable score: refused, ungraded, or failed without a tool or source error, as [unscored runs](../../shared/evidence.md#unscored-runs) defines |
| Tool or source failure | A tool call, connector or knowledge source in the example's response failed, timed out or returned nothing, or diagnostics name a tool, connector or source failure for that example, whatever the grade |
| Check may be unfair | The check's reasoning contradicts or ignores the recorded answer, `gradeResponseMismatch` flags it, the check's 0 is on the **Unexplained zeros** line, or the person chose "The check needs changes" |
| Answer wrong | The check is fair and the answer misses what it requires, or the person chose "The answer needs changes" |

Run-level diagnostics that name no example, such as failed calls in
`reliability.toolCalls`, `issues` and failed stage attempts, put no example in
a group on their own. Report them in the **Run health** line of
[What this run used](#what-this-run-used), and every example can still pass.

Build the groups in the results turn, unless an independent review holds the
grades; then build them once its review questions end. Review answers can move an
example later; say what moved. When no example failed, write only
"**Failure groups:** every example passed." and no table. If any example
failed, show **Failure groups** with every group's count, including empty ones,
and one real example for each non-empty group, its short name and what went
wrong, without personal details. A table is optional. Recommend for the largest group. On a tie,
take the more severe: tool or source failure, then not graded, then check may
be unfair, then answer wrong. Write **Recommendation:**, then that group's
name first and follow its row in the [recommendation table](review-checkpoint.md#next-step).
