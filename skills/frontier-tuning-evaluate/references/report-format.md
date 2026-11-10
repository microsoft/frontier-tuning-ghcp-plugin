# Full report format

This file owns what the [full report](full-report.md) holds and how it
looks. The full report owns when it is written, and
[report saving](../../shared/report-saving.md) owns where it goes.

## Layout

Follow the shared [file rules](../../shared/report-layout.md#file-rules),
[escaping](../../shared/report-layout.md#escaping) and
[stylesheet](../../shared/report-layout.md#stylesheet).

Open with the task title, rubric scores, case table, findings and linked answers.
Use actual rubric, sample and repeat counts; label absent evidence.
Include [recorded context](#report-context) near the title.
Keep exact scores visible without color or hover, row and column headers
and keyboard-accessible evidence links. Name the source, aggregation and scored counts;
mark limited or absent coverage by rubric in one note below the table.
Never rescale values, invent quality percentages or imply an undeclared scale.

Both tables compare repeat scores. Add key observations to the case table.
Findings explain what worked and each failure pattern's behavior, impact,
linked answer and grading evidence, and suggested investigation.
Distinguish agent defects, evaluator issues and unresolved questions.
Scope observed counts to these samples and repeats, not general reliability.
Suggest a focus for Optimize without prescribing or starting an optimization.
A small or synthetic baseline is not a production quality guarantee.
Unresolved grading rows are not a count of failed grades.

Label assistant observations separately from automated
grading and actual human judgments.
Say content may be sensitive and need review before sharing.

Use `<section>` only for examples, one per sample with all its repeats.
Show each full request once; use unique sample and repeat IDs.
Use one disclosure per repeat for the rendered answer and grader feedback,
without an outer case disclosure.
Keep repeat links outside closed disclosures and target content inside them,
so one activation reveals the answer or grading without scripts.
State shared scale, review-status and provenance caveats once.
Keep exceptions beside their evidence.
Use at most three disclosures in Technical evidence, without nested disclosures.
Put criteria, scoring, failures and review in **Evaluation details**;
jobs, versions, usage and diagnostics in **Run details**;
provenance and raw artifacts in **Original evidence**.
Keep decision-relevant limitations outside this appendix.

Keep all five [results table](results-review.md#results-table) columns,
[Noise and headroom](results-review.md#noise-and-headroom),
full [usage](results-review.md#what-this-run-used), job IDs, report time
and every diagnostic stage and issue.
Write scores, means and point losses to three decimals.

Missing, null, unscored and unknown grades need distinct text labels, not
`0.000`. A zero row with no explanation is not proof of failure or
inapplicability. Retain raw values; label diagnostic conflicts as unresolved grading.
Keep genuine graded zeros. Never invent reasons or alter scores.
Missing usage, duration and cost are not zero; measured zeros remain zero.

### Report context

Address the reader as "you" or use neutral phrasing.
Near the report title, show recorded job creation and completion times from
status (`createdAt`, `completedAt` or `evaluationCompletionDateTime`), with
their time zones. A range across jobs must retain each
job's times in Run details. Label absent times and time zones as not recorded.
Never infer a zone. `updatedAt` is not completion time.
Use a range only when all bounds are recorded. Keep report generation time separate.

Show the [Cost](results-review.md#cost) line near the title, outside any
disclosure, so the reader sees that cost is not available and what the
evaluation covered.

Show recorded sample split labels and counts, including unknown assignments
when coverage is partial. Otherwise write "Sample split not recorded".
An evaluation role alone does not establish held-out independence.
Do not infer splits from names or usage.

### Stylesheet

Use `.labels` for reviews and text in `.yes` and `.no`.
Use `.aggregates` for each repeat's reported service aggregate below the title.
Label them as reported values, not percentages or validated reliability measures.
Use `.overview` for both tables and `.rubric` for Performance.
Keep names prominent and observations muted.
Wrap wide tables in a labelled, keyboard-focusable `.table-scroll`.
A `<meter min="0" max="1" value="…" aria-hidden="true">` may accompany a visible
score only on a declared 0 to 1 scale within range, never a held or absent score.

### Versions

Retain `displayName` and `version` from `skillResults` or `execution.skills`,
`snapshotMetadata` ID and counts, `baseModelName`, `harnessStrategyType`
and CLI `--version` in job details.
Write "not reported" for absent fields and for rubric, dataset and configuration versions.

### Status

**Run succeeded** is Yes when every job is terminal and succeeded.
Use **Provisional baseline**. Missing reviews or disagreements
do not automatically block continuing to Optimize.
Keep review counts and disagreements in Technical evidence.
"I'm not sure" and a skipped example are not reviewed.
[Readiness](readiness.md) owns the tuning recommendation.

### Overall score

Show the service's `aggregate.overallScore` or `evaluationMetadata.overallScore`,
the mean of each check's
scores over the graded examples, then the mean of those per skill, then the
mean over skills.
Show the graded-example sum over count.
When it differs at three decimals, label it "computed locally" and say why;
when [unexplained zeros](results-review.md#results-table) cause it, name them,
and say whether the service counts them only when returned evidence shows it;
otherwise state the match. Do not assume unreported settings.

### Failure groups

Keep the [failure group](results-review.md#failure-groups) names, and place samples by that rule.
**Agent failures** holds Answer wrong and Check may be unfair.
**Infrastructure and tool failures** holds Tool or source failure, Not graded,
and failed stage attempts, retries and resubmissions from diagnostics. Failed
stage attempts, retries and resubmissions are run-level. List them apart from
the samples, in no sample's group.
List sample names and IDs, or "None". Check may be unfair has
`id="check-may-be-unfair"` and every "Possibly unfair" sample, even passing ones.
Keep groups exclusive unless evidence establishes both causes for a sample.

Under **Failure modes**, list each [mode](failure-modes.md), its status,
sample IDs and what to improve, or "None". While an
[independent review](results-review.md#independent-review) holds the grades, say
they come after its review questions.

### Review labels

Under `<h2>Review labels</h2>`, keep [known labels](review-checkpoint.md#review-questions)
and counts. Start paragraphs with job ID, a space, then sample ID.
Put each [label field](review-checkpoint.md#review-questions) on its own line,
`agentView` not on the verdict line. For unreviewed samples use only `not reviewed`.
Retain labels in later reports.

### Grader review

Retain names, IDs, grading, tokens, context, sources and repeat inputs.
Link grades to quality-check criteria available in context as
[check identity](../../shared/evidence.md#check-identity) says, and say when
a check ID came back null. Label absent criteria and sources.
Show check names, scores, scales and returned reasoning.
Show points lost below 1 only on a declared 0 to 1 scale within range.
Never guess why points were lost. When the reasoning doesn't account for the
points lost, or contradicts the answer, mark the check "Possibly unfair" with
the reason and a link to `#check-may-be-unfair`. A not-graded example says
"Not graded" and shows no score or returned value.

### Answers and raw evidence

Render answer Markdown in `.answer` as paragraphs, headings, emphasis, lists, blockquotes,
tables and code. Treat embedded HTML as text, never as report markup.
Keep images and ambiguous formatting as text. Preserve wording, source IDs,
amounts and the exact original answer
in an escaped `<pre>` in Original evidence, linked from its repeat.
That `<pre>` holds only the answer text, with no request, score or field labels.
Render plain text as paragraphs.

Keep tool messages and execution evidence with their repeat; label missing
steps and unverified traces.
[Inspect one example](inspect-example.md) re-runs; it does not recover a trajectory.
