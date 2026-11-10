# Report the evidence you observed

| Evidence | Report |
| --- | --- |
| Actual answer and trajectory | What the agent returned and what its tools reported |
| Grading | Each returned score, scale, reasoning and grading status |
| Coverage | Requested cases, returned cases, graded cases, exclusions and read failures |
| Comparison | Matched samples, rubric definitions, model, strategy and relevant source versions |
| Usage | Measured units and their coverage; price only from an authoritative source |
| Completion | Resource saved, job accepted, running or finished, or verified business outcome |

Retain missing grades as unknown. A reported numeric zero is a measurement,
except as [unscored runs](#unscored-runs) says.
Pending and excluded cases need their actual status and follow-up evidence.
Evaluation virtualization and live runtime actions have different effects;
a write during an evaluation shows only simulated behavior.

Offer the person a review of actual high- and low-scoring answers and grading
when their judgment would help. Disagreement can reveal a faulty check or a
misleading aggregate.
Treat provider-suggested validation scores as proposal evidence and follow
with an agreed independent evaluation.

## Scale fit

Report each score as returned, beside its declared scale.
When the row declares 0 to 1 and the score lies within it, also give the score
as a percentage of that scale (0.9375 is 93.8%). Do not convert any other
scale. A rubric declaring 1 to 5 has returned Score 0.5, so that mapping is
not established.
Never present Score 1.0 as the scale's maximum or write it as "x / Max".
Report the declared scale and the observed range together ("declared 1 to 5;
observed 0.5 to 1"). Flag the mismatch when a score falls outside the declared
range, or when every score of a wider declared scale lies within 0 to 1. Never
show those scores as percentages or rescale them.

## Unscored runs

A run without a usable score says nothing about quality. Shown as 0, it would
drag the mean down for a plumbing problem. Sort each run, one sample in one
job, by its sample `status`, rubric results and the job's diagnostics, never
by the answer's wording. Its kind is the `kind` of an `excluded` entry in the
[Evaluate record](evaluate-record.md#file):

| Kind | Fits when |
| --- | --- |
| Refused (`refused`) | `Excluded` as skill-mismatched: `StatusMessage` counts it ("1 skill-mismatched") and diagnostics report `AllRubricsNotApplicable`. The agent answered without invoking its skill, typically a request outside the skill's task. The provider resubmits it up to its retry cap (`totalResubmissions`, `samplesNearRetryCap`) |
| Failed (`failed`) | `SkillFailed` or `Failed`: the skill or the run errored before an answer could be graded |
| Ungraded (`ungraded`) | Any other `Excluded`, every rubric score null, or grading skipped, crashed or timed out |

A graded refusal, where the skill ran, declined and was scored, is a quality
result: it keeps its score and counts in the mean.

Report an unscored run as not graded or failed, never as 0 or a pass, even
when the JSON holds a 0 for it, and keep it out of every mean and the
[noise band](#noise-band-and-headroom). Its run still counts toward usage when
measured.

In a `--samples` read, a check's 0 with empty or missing reasoning, while the
sample's other checks score, is not a grade. Drop that check from that sample
in every repeat, in local means, the band and both runs of a
[comparison](#compare-runs), before checking states. Name each sample and
check. Compare service aggregates, such as `evaluate compare`, only with each
other as returned.

## Noise band and headroom

A single run supports a case-level observation. Quantitative uncertainty
remains unknown until the available repeats and coverage support a
calculation. For repeated baselines, retain every run and matched per-sample
scores. Use an explicit, reproducible local calculation when reporting means,
paired deltas, variation or confidence intervals, and give the counts and
method. For repeated evaluations, that calculation is this band. Zero
observed variation does not require more spending until scores differ, or
prove the agent is reliable on all tasks. Unread or ungraded results remain
unknown, and different examples cannot be paired.

Group the jobs before building the matrix. A repeat group shares one subject, one
execution configuration and one grading configuration. The subject is the
job's `baseModelName` when the jobs were started with `--per-model`. It is
the candidate set when they were not. Execution configuration includes
`harnessStrategyType`. Grading configuration is the check names, their
declared scales, and any rubric definition or version the job or the results
record. A recorded definition or version that differs is a different group.
`evaluate results --samples --schema samples-v1` does not return that
definition or version. Do not read the current rubric and treat it as the
one those jobs used. When the jobs do not record it, still compute the band
from the recorded names, scales and scores. Do not claim the criteria text
is unchanged. `--per-model` jobs for different models are not repeats of
each other. Compute one band per group. A group of one job is one repeat, so
its headroom is Unknown. Do not pool groups into one matrix.

Build a score matrix from each job's samples. One row per `promptId`, one
column per job. Pair by sample ID, never by row order. A cell's score is the
mean of that sample's non-null rubric scores. Leave a sample out of `n` when
it is [not graded](#unscored-runs), its scores are null, or it is missing from any job. After
the judgment sentence, name them: `Left out of the graded examples: <ids>.`

| Case | Include |
| --- | --- |
| One repeat | **Headroom Unknown**. Say that another repeat of the same group would measure it. Do not print a band. |
| No graded sample in every job | **Headroom Unknown**. Name the left-out sample IDs. Say that graded scores on those examples would measure it. |
| Every included score is the same after rounding to 10 decimal places | `zero observed variation in <r> repeats` and that the band is not measured. Do not apply the score-step floor. **Headroom Unknown**. Say that scores that differ would measure it. A rubric mean of 0.1 and 0.2 is the same score as a rubric mean of 0.15 and 0.15. |
| Two or more repeats, and the scores vary | The band, `n`, `r`, `s`, the mean, and **Headroom Yes** or **Headroom No** |
| Included scores do not fit the declared scale | **Headroom Unknown**. This overrides the Yes, No and measure sentences above. Follow the unfit-scale sentences below. |

The band is `2 × √2 × s ÷ √(n × r)`, where s is the pooled within-sample
standard deviation, floored at the smallest observed score step divided by `n`.

`s` is the square root of the mean of the rows' sample variances. Each row's
variance divides the squared deviations by `r − 1`. Round each included score
to 10 decimal places before treating scores as the same or as unique. Use that
same rounding when a declared scale minimum or maximum must match, including
the 0 to 1 ceiling check, whether a score fits that scale, and a comparison's
scale check. When every
included score is the same after that rounding, write zero observed variation
and do not measure a band. The floor is the smallest positive gap between
those sorted rounded scores, divided by `n`. The printed band is the larger of
the formula and the floor. Compare headroom to the unrounded band, not to the
three-decimal print. Headroom exceeds that band only when it is greater and
the two values do not match after rounding each to 10 decimal places. A match
does not exceed it.
Use the unrounded scores for the mean and the standard deviation.

Headroom is the declared scale maximum minus the mean of the included scores.
Yes when headroom exceeds the band. No when it does not. Unknown when the
included samples do not share one declared scale. Every non-null score that
contributes to a cell mean must declare that scale. A score with no
`scoringScale` makes the scale undeclared, even when another score on the
same sample declares 0 to 1. Headroom is then Unknown. When the scale is
undeclared, write "of an undeclared scale" instead of a maximum. Headroom is
also Unknown when the included scores do not fit that declared scale. The fit
is the mismatch in [scale fit](#scale-fit).
Write `The score units need confirming.` Print the mean. When the band is
measured, also print the band, `n`, `r` and `s`. Do not write a maximum, a
percentage, or the ceiling note. Do not say that another repeat, or scores
that differ, would measure it. Leave the scores as returned. Print an
integer maximum as an integer, as in "of 1" or "of 5", only when the scores
fit. Do not add a percentage in this paragraph.

When the mean matches 0.95 after rounding to 10 decimal places, or is greater,
on a declared 0 to 1 scale, add: `The mean is at or above 0.95 on a 0 to 1 scale, near the ceiling.`
Eighteen scores of 0.95 are that case. Do not compare the raw mean with an
exact `>= 0.95` check.

## Compare runs

Before reporting a delta, check actual sample membership/content, rubric
definitions and grading coverage. Matching IDs alone do not prove the same
version or content; verify those.
Only subtract compatible results. When sample
coverage differs, policy or rubrics changed, or historical inputs are unknown,
report the individual scores without a delta. Label any qualified local subset
analysis; never silently average it into the provider aggregate.

A check that is numeric in one run and null or missing in the other, or whose
declared scale differs, is not a delta. A declared scale matches when its
minimum and maximum match after rounding to 10 decimal places. Check every
matched returned sample, including one left out of the mean. Different repeat
counts stay comparable when each check keeps the same state and scale. A
recorded rubric definition or version that differs is a different grading
configuration. `evaluate results --samples` does not return that definition or
version, so its absence is not a mismatch and is not a reason to skip the band.
A paired delta compares two runs, and each run must itself be one repeat
group. `evaluate compare` supplies summaries and warnings; the product
guidance establishes whether the runs are comparable.

### Noise label

When [compare runs](#compare-runs) allows a delta, label a paired mean delta
against a baseline as above noise, within noise or below noise, using that
baseline's [band](#noise-band-and-headroom). Do not use the
candidate's band. The label is a heuristic, not a statistical significance
test. Report it with the baseline band, and don't run a significance test on
the repeats or call a delta significant.

Pair by sample ID. The delta is the mean of each sample's candidate mean minus
its baseline mean. Above when the delta exceeds the baseline band, below when
the negative of the delta exceeds that band, otherwise within. Exceeds means
the value is greater and the two numbers do not match after rounding each to
10 decimal places. A match is within. Do not test the delta against the
negative band: a small positive delta exceeds that negative number and is
still within. Compare to the unrounded band, not the three-decimal print.
Print the delta and the band to three decimals, with the sign on the delta.
Label it above noise, within noise or below noise, and include the baseline
band. Wording is not fixed. Substitute the numbers you calculated. Do not
copy a number from this file.

Do not report a difference when the sample IDs differ or the check names on a
sample differ. Before subtracting, each check must have the same numeric, null or
missing state, and the same declared scale, in every repeat of both runs,
on every matched returned sample ID. That includes a sample left out of the
mean because a repeat is null. A check that turns null or missing, or whose
`scoringScale` differs after rounding each bound to 10 decimal places, is not a delta. Withhold the delta for a
check or recorded rubric when that check state, declared scale, or recorded
rubric differs. Each run must be one repeat group. When either run
contains more than one group, do not combine those groups into one delta.
A baseline and a candidate may name different subjects. That difference is
the comparison, not a reason to withhold the delta. Label it above noise,
within noise or below noise. When you do not report a difference, explain
why and show both means. Do not write above noise, within noise or below
noise. The reason names what failed: the checks differ, the graded sample
IDs differ, sample coverage differs, policy or rubrics changed, historical
inputs are unknown, the baseline band is not measured, the baseline band is
unknown, or a run contains more than one repeat group. Withholding the delta does not
withhold a checkpoint or tuning choice.
A within or below label is not an improvement. Do not write improved, better,
outperform, fixed or resolved for those labels, or for any label when either
run has fewer than three repeats; name each run with fewer than three repeats.
Per-rubric deltas can be noisy when provider aggregates count earlier
invocation rows. Say whether the basis is rows or samples before treating a
small difference as a behavior change.

## Retain usable evidence

Keep requested and service-reported settings apart, including strategy and
model. Retain exact resource and job IDs, relevant versions, original and
candidate content, sample IDs and roles, observations and outstanding work.
Keep only necessary non-sensitive references in conversation or agreed
task-local records, respecting storage preferences.

Read a known job directly rather than substituting the latest history row.
Use bounded history only to recover a missing reference. A later session
may lack context; recover missing facts from actual state rather than
claiming retained knowledge. [Environment operations](environment-operations.md)
owns target resolution; [conversation](conversation.md#human-checkpoints-between-stages)
owns which decisions remain valid.

## Elapsed time

While a run is in progress, read the exact run's status with the matching CLI
status command and report what it returned. Elapsed time is **derived**: the
current time, converted to UTC, minus the start.

| Status read | Start field |
| --- | --- |
| `evaluate status`, `tune status` | `CreatedAt` |
| `skills refine status`, `rubrics refine status` | `CreatedDateTime` |

These are UTC strings with a `+00:00` offset, such as
`2026-09-28T09:04:43.3190000+00:00`. An exact submission receipt time can also
serve as the start. `UpdatedAt`, `LastUpdatedDate` and `LastModifiedDateTime`
are record updates, not a start or progress.

- Read a fresh current time rather than reusing the injected `current_datetime`,
  which is from the turn's start and can carry a local offset. Parse both times
  as offset-aware instants and subtract them; never compare wall-clock digits.
  Some JSON parsers turn these strings into local-time values, so keep the
  offset through the subtraction. For example, in PowerShell
  `([DateTimeOffset]::UtcNow - [DateTimeOffset]$job.CreatedAt).TotalMinutes`
  (or `$job.CreatedDateTime`; `ConvertFrom-Json` yields local values), or a
  POSIX shell's `date -u +%Y-%m-%dT%H:%M:%SZ` for the current UTC time.
- `initial_wait`, delays, sleeps and timeouts are upper bounds on how long a
  call may block, and calls often return in seconds. Never add them up as
  elapsed time.
- Name the start field beside the value. If the current time is
  `2026-09-28T11:19:03+02:00` and `CreatedDateTime` is
  `2026-09-28T09:04:43.3190000+00:00`, report about 14 minutes since
  `CreatedDateTime` (derived), not two hours. `CreatedAt` can move forward on
  resubmission, so it is the latest record creation unless an earlier receipt
  or observation is known.
- If the start or current time is unknown, say elapsed time is unknown instead
  of estimating one. Elapsed time is not progress, execution duration or an ETA.

## Outcomes

Verify a saved resource or consequential operation from its actual state,
not a command handoff. Preserve both successful sections and failed reads.
A bounded list, missing record or empty trace does not prove absence.
Separate service acknowledgement, observed completion and verified business
outcome, including a completed wrapper with a failed child operation.

A grade is not verified business completion. Instructions alone do not
establish read-only or synthetic enforcement. The stage operation owns its execution and diagnostic contracts;
[work context](work-context.md) owns authorized sources and faithful inputs.

## Unavailable diagnostics

A diagnostics read can fail while the run's other evidence is intact.
`evaluate diagnostics` can say diagnostics are not available, and a
diagnostics read can return HTTP 404 or not found while the status and results
reads of the same ID succeed. That is missing evidence. It does not show that
the evaluation, the job or the agent failed. The status read says whether the
run finished.

After `evaluate diagnostics` fails for a finished evaluation, do not read it
again in this conversation. Never rerun, resubmit or start a fresh execution
to fill the gap. A fresh run is a separate paid choice.

Report what each returned source supports:

| Source | Supports |
| --- | --- |
| Recorded answer in `execution.response` | What the agent answered |
| Tool messages in `execution.response` | What those tools returned, not every step the agent took |
| Rubric results | Each grade, its scale and its reasoning |
| Status | Whether the run finished, its model, strategy and times |

Without diagnostics, the run's tool-call counts and latency, trigger rates,
retries, resubmissions, stage attempts and issues are unknown, and so is its
full list of steps. Say so, and leave conclusions about tool reliability,
routing and retries open. Do not derive those values from the recorded
messages or present the messages as the complete trajectory.

## Check identity

A grade carries its check's returned `name`, and sometimes an `id`. Tie a
grade to a saved check by ID only when its returned `id` is non-null and
equals the saved check's ID. A null `id` matches no check, even when the
request that created the check supplied that ID. When a grade's `id` is null,
say the check ID came back null. Never fill it in from the request or a saved
check, invent one, or say the check's identity was verified.

Without a matching ID, show the grade under its returned `name`. When exactly
one saved check's `displayName` equals that name, you may show that check's
criteria beside the grade. Label them its current criteria, which can differ
from the criteria the grader used. When no saved check or more than one has
that name, say the association is unresolved.

## Recover

[Recovery](recovery.md) holds the shared recovery principles and where each
recovery lives. Reuse exact target and run IDs and requested content. A known pre-dispatch
refusal means the request was not sent; correct it within the accepted plan.
Honor cancellation. For an unknown effect, reconcile with exact reads before
another mutation; retain partial evidence rather than creating a replacement
environment or job.

Diagnose failed paid work from existing evidence through the owning stage.
An exact fixed step already covered by the accepted plan can continue only
when the prior outcome is resolved. A timeout or notification does not
establish service state. Resume the original task without replaying it.

When a failure points at this computer's setup rather than the request, such
as a plugin that behaves unlike its guidance or a CLI that fails before
reaching the service, and the CLI reference doesn't explain it, offer
[troubleshooting](troubleshooting.md), and run it when the person agrees.
