---
name: frontier-tuning-evaluate
description: >-
  Run, inspect and explain evaluations of skills, agents and workflows. Use
  for running or reviewing baselines, checking evaluation progress, inspecting
  answers and scores, understanding evaluation results and how scores vary
  across runs, reviewing grading with the person, investigating questionable
  grades and correcting the checks behind them, generating evaluation reports,
  and resuming an existing environment where the person left off, without
  searching Copilot chat or session history.
---

# Frontier Tuning Evaluate

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), before acting, including when the person
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

This skill owns the **Evaluate** stage. It checks whether the agent answers
correctly and whether the quality checks judge it fairly. It ends with
results the person understands and their next-step choice; reviewing answers
is offered, not required. Status lines use the
**Evaluate** stage name with no step: each is exactly
`**Evaluate · <actual status>**`.

## Evaluate

Recommend a small useful evaluation, normally with Simple. Recommend three repeats unless another count is agreed.
Three is the smallest count that gives a usable noise band with some margin.
Describe examples and repetitions as the work to run, not a price.
Before evaluation, native inference (including a fresh example re-run), rubric generation or provider refinement, read and follow
[cost disclosure and human approval, skills/shared/cost-acceptance.md](../shared/cost-acceptance.md).
Read-only result inspection does not need that contract.

Read actual answers, grades, coverage and tool outcomes. A single run can
reveal a case-level problem; variation needs the
[noise band, skills/shared/evidence.md](../shared/evidence.md#noise-band-and-headroom).

Recommend one next action from the observed problem. A good result may need
no change, and stopping without a change is a valid outcome. Correct incorrect
checks with [Rubric tuning](references/rubric-tuning.md), then run a new
baseline. Examples that miss the task still go back to Setup. The person
chooses at the native Evaluate checkpoint in
[Next step](references/review-checkpoint.md#next-step) before the stage ends.
Its choices continue with the `frontier-tuning-optimize`,
`frontier-tuning-setup` or `frontier-tuning-deploy` skill, or pause, as
[readiness](references/readiness.md#where-each-choice-leads) says, carrying
the context the guide lists under
[Move between stages, skills/GUIDE.md](../GUIDE.md#move-between-stages).

## Working with the person

Honor the [latest request's scope, skills/shared/conversation.md](../shared/conversation.md#guide-the-conversation).
A report request on a running evaluation is not a progress request;
[full report](references/full-report.md) owns that reply.
For progress on an identified evaluation, make exactly one foreground
`frontier-tuning -o json -e "<ALE_ID>" evaluate status "<JOB_ID>"` call with
no waiter command or async mode, even if an earlier waiter exited. The job ID
is its only positional argument; `-e` names the environment. Report its status
and elapsed time in minutes from `createdAt` to the snapshot observation time if
supplied, otherwise current UTC. Missing timestamps mean elapsed time is unknown.
If the status read shows the job failed, follow the
[exit 1 row, skills/shared/cli.md](../shared/cli.md#wait-for-an-evaluation) in the same turn;
otherwise make no further guidance reads.
The [CLI contract, skills/shared/cli.md](../shared/cli.md#wait-for-an-evaluation) owns monitoring.

To resume or check an existing environment, read its current state through
[environment inspection, skills/shared/environment-operations.md](../shared/environment-operations.md#find-and-inspect-the-target) before anything else, and never resubmit a
run whose outcome is unknown. Resuming establishes context and does not by
itself start Evaluate work. Orient the person from that state and, unless they
asked for a concrete operation, clarify their intent before stage-specific
work.

When the environment list is empty, by the
[directory reading rules, skills/shared/environment-operations.md](../shared/environment-operations.md#report-only-the-returned-page),
say no environment exists yet. Ask in one plain question which
agent they want to evaluate and what a good answer from it looks like, and say
a baseline needs a few of its real requests with the expected behavior. Offer
to prepare them with the `frontier-tuning-setup` skill
([Setup, skills/frontier-tuning-setup/SKILL.md](../frontier-tuning-setup/SKILL.md#complete-setup-for-evaluate)).
Don't ask for an ALE name or ID, since there is none to give. When the list
has environments, the person picks from it.

In the results turn, read [results review](references/results-review.md),
[review checkpoint](references/review-checkpoint.md),
[full report](references/full-report.md),
[failure modes](references/failure-modes.md) with
[failure notes, skills/shared/failure-notes.md](../shared/failure-notes.md), and
[report saving, skills/shared/report-saving.md](../shared/report-saving.md): picking and announcing the report
file needs report saving's commands, and the failure modes are found with the
results, before the report and record are saved. Read report saving again in the turn
that writes or skips the report, for the git recheck. Read
[readiness](references/readiness.md) too, before any question: the checkpoint
question carries its recommendation.

Read [report format](references/report-format.md) in a turn whose reply
announces a full report path, because the turn that later writes the report
reuses what is already loaded. Read it before any other report write too.
Explaining results without announcing or writing a report does not need it.
Read [report layout, skills/shared/report-layout.md](../shared/report-layout.md)
with it, since report format follows its file rules, escaping and stylesheet.

After a reply that announced a full report path, the
[full report](references/full-report.md) governs the next turn: the report is
saved or safely skipped first, whatever the person asks, unless they decline it
or name another place, and then their request continues. Review does not need
to finish first, except an independent review. Then save after its review
questions. Follow the rules already loaded from
`references/full-report.md` for rechecking the announced target and for
writing or declining the report, and `references/report-format.md` for its
contents.

Open plugin Markdown only with `view` or `view_range`; never call `grep`, `rg`
or another search tool on it. To find a section, view the file.

When the person asks why a run failed, answer with a note on that run as
[failure modes](references/failure-modes.md#a-question-about-one-run) says,
with [failure notes, skills/shared/failure-notes.md](../shared/failure-notes.md).

When the person says in any turn, outside a review, that a grade is too high
or too low, follow [review questions](references/review-checkpoint.md#review-questions).

## What each file holds

| File | Holds |
| --- | --- |
| [Run an evaluation](references/run-evaluation.md) | Planning and submitting a run, repeats, the waiter's timing, progress and the usage estimate |
| [Read results](references/read-results.md) | Interpreting scores and grading, recorded tool outcomes such as access denials, provider quirks and comparisons by link |
| [Results review](references/results-review.md) | The results turn, the results table, usage, cost, run health, noise and headroom, and failure groups |
| [Review checkpoint](references/review-checkpoint.md) | The optional review of the answers, review labels, the recommendation and the next-step checkpoint |
| [Readiness](references/readiness.md) | Ready or not ready, the ceiling signals, where each checkpoint choice leads, the only hard stops, and recording the choice |
| [Failure modes](references/failure-modes.md) | Notes on what went wrong in each run, grouped into failure modes the person confirms and ranks |
| [Full report](references/full-report.md) | When the HTML report is written, saved or skipped, report-only requests and the turn after it is announced |
| [Report format](references/report-format.md) | What the HTML report holds: sections, stylesheet class usage, readable answers and original evidence |
| [Inspect an example](references/inspect-example.md) | A paid re-run of one example to show its steps |
| [Rubric tuning](references/rubric-tuning.md) | Correcting a check that misjudged answers, check generation and refinement, and the new baseline after a change |
| [Eval design](references/eval-design.md) | Building or improving samples and checks and the coverage check |
| [Hold-back, skills/shared/hold-back.md](../shared/hold-back.md) | The final-validation hold-back, shared with Optimize |
| [Report layout, skills/shared/report-layout.md](../shared/report-layout.md) | The report's file rules, escaping and stylesheet, shared with Optimize |
| [Start an evaluation, skills/shared/evaluation-start.md](../shared/evaluation-start.md) | The exact start command, repeats and per-model jobs, shared with Optimize |
| [Evaluation failures, skills/shared/evaluation-failures.md](../shared/evaluation-failures.md) | Diagnosing failed or stalled runs, shared with Optimize |
| [Failure notes, skills/shared/failure-notes.md](../shared/failure-notes.md) | How to write a note on a failing run, shared with Optimize |
| [Native trials, skills/shared/native-trial.md](../shared/native-trial.md) | A requested native run of one request and its recovery, shared with Optimize |
| [Directory data, skills/shared/directory-data.md](../shared/directory-data.md) | Reporting identity-tool calls, shared with Optimize |
| [Evaluate record, skills/shared/evaluate-record.md](../shared/evaluate-record.md) | The baseline's IDs, noise, rubric version, review labels and the person's decision, saved beside the report for Optimize |
