---
name: frontier-tuning-evaluate
description: >-
  Run, inspect and explain evaluations of skills, agents and workflows. Use
  for running or reviewing baselines, checking evaluation progress, inspecting
  answers and scores, understanding evaluation results and how scores vary
  across runs, reviewing grading with the user, investigating questionable
  grades and correcting the criteria behind them, generating evaluation reports,
  and resuming an identified evaluation to inspect its progress or results,
  without searching Copilot chat or session history.
---

# Frontier Tuning Evaluate

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), with the `view` tool before acting, including when the user
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

The goal: the user knows how well their agent does on real requests, whether
the criteria grade it fairly, and what to do next. Use the CLI for every fact; the
[CLI reference, skills/shared/cli.md](../shared/cli.md) has the commands.
Status lines read `**Evaluate · <status>**`.

These rules exist because the model gets them wrong without them. Everything
else, use judgment.

## 1. Find what to evaluate

Resolve the environment, skill, samples and criteria from the CLI. If the user
has no environment yet, say so, ask which agent they want to evaluate and what
a good answer from it looks like, explain that a baseline needs a few of its
real requests with the expected behavior, and offer to prepare them with the
`frontier-tuning-setup` skill
([skills/frontier-tuning-setup/SKILL.md](../frontier-tuning-setup/SKILL.md)).
Read existing evaluations first; a usable recent baseline may already answer
the question.

**Readiness.** For a prepared tuning environment approaching its first baseline, use
Setup's [configuration review, skills/frontier-tuning-setup/SKILL.md](../frontier-tuning-setup/SKILL.md#assess-readiness-and-recommend-the-next-action),
reusing an unchanged current review. When readiness is not yet decided,
recommend the optional backend assessment before proposing the baseline plan,
not as an aside afterward. Ground its value in the goal, inspected configuration
and remaining uncertainty. Recommend useful corrections to known problems
without making an assessment or those corrections prerequisites for evaluation.

For later work, offer readiness when its findings would help the user decide
what to address. Keep it discoverable even when another action is more useful.
When the user explicitly asks to run the evaluation,
don't offer it first: go straight to the run plan and cost question, and note
in one line that a readiness check is available any time.

When offering it,
briefly explain in everyday language that it helps find configuration gaps or conflicts before spending
time and money on evaluation, that it's optional and they can go straight to a
baseline. Before requesting execution, establish that its whole tuning-environment scope
respects protected-sample boundaries and include the CLI's cost disclosure
in one explicit assessment approval.
Offer only once, honoring any earlier assessment or decision in Setup or Evaluate,
including a decline. Assess readiness whenever the user requests it,
including after configuration changes or before later evaluations.

If accepted or requested, use the backend `health quality check` for the
intended environment rather than independently duplicating its checks. Before
starting, verify that its environment-wide scope respects protected-sample
boundaries and that approval covers its disclosed costs and effects. Accepting the assessment
does not waive these safeguards. When you ask with a native choice, use
**Run readiness check / Not now**, not the evaluation's **Accept cost and
run**, and keep the cost disclosure in the question.

Reuse approval that covers the same assessment and disclosed effects.
Request additional authorization only when an applicable requirement calls
for it, not because LLM use is assumed to incur a separate charge. If required
authorization is missing, explain what is needed and keep the backend
assessment pending rather than substituting an independent review.

Interpret the report against the user's goal. Lead with the overall result and
the most important finding, then give enough context to act on: which readiness checks
fell short, why, and what the report recommends, in everyday language, with a
concrete next step rather than a lengthy checklist. Offer to show the full
report. Distinguish configuration readiness from demonstrated
answer quality, verified runtime access or production readiness. State
coverage limits, including any unassessed model or tool requirements, and treat
skipped or errored checks as unknown. Keep the assessment advisory. After the
assessment or a decline, recommend a baseline when appropriate. Users can
proceed despite non-blocking concerns; protected-sample safeguards, cost
approvals and other required authorization still apply.

## 2. Plan, hold-back and cost

Once the user chooses to run a baseline, discuss its configuration, any
outstanding hold-back decision and cost approval. Recommend a small useful run
using the skill's development samples, one model and `Simple`. Choose the repeat
count for the user's goal. A single initial run can give a first view of
performance; recommend three repeats when the goal includes checking whether
scores vary. State the plan as examples × repeats and jobs, and what it does
and doesn't test.

**Criteria.** Before starting a run, follow
[unreviewed criteria, skills/shared/cli.md](../shared/cli.md#unreviewed-criteria).

**Hold-back.** When preparing a skill's first baseline without an earlier
decision, ask as its own question whether to hold any samples back for
a final check after tuning. Ask even when you'd recommend none, such as with
very few samples; the user decides. Ask it in plain words and say why, for
example: "Should we set a few examples aside that we never use to improve the
agent? At the end we test on them, to see if the improvement holds on requests
it hasn't seen." Avoid terms like held-out, validation split or development
samples in the question. Their answer classifies the samples:
held-back ones are validation, every other sample in the run is development.
Never read, report or tune on validation samples' requests or answers. In
the same question, offer to save the answer in the record
([records, skills/shared/cli.md](../shared/cli.md#records-and-reports)), so a
later session keeps the split.

For existing work with a missing or uncertain split, follow
[protected evidence, skills/shared/cli.md](../shared/cli.md#protected-evidence-and-comparisons).
The hold-back question is not a prerequisite for non-sample analysis.

**Cost.** Follow [cost and authorization, skills/shared/cli.md](../shared/cli.md#cost-and-authorization)
before any evaluation run: put the plan and "Cost is not available. This may incur
charges." in the question, and wait for an explicit **Accept cost and run**. A "yes" to
something else, silence or autopilot is not approval. Material changes need new
approval.

## 3. Start, then wait

Start each repeat as
[start an evaluation, skills/shared/cli.md](../shared/cli.md#start-an-evaluation)
shows, always with `--skill-id`. One accepted plan covers all repeats. Show
every returned job ID, then start the waiters as
[wait for an evaluation, skills/shared/cli.md](../shared/cli.md#wait-for-an-evaluation)
says. Tell the user plainly that the results aren't ready and how long a similar
earlier job took if known. With waiters running, say you'll report the results
when the jobs finish and that they can ask for progress meanwhile; without
background commands, ask them to check back for progress. Never resubmit a job whose outcome is
unknown.

## 4. Progress

For a progress question, make one `evaluate status` call per job and give
status and minutes since `createdAt`. If a job failed, read
`evaluate diagnostics` once and explain; don't start a new run. When the host
reports that a waiter finished, act on its exit as the CLI guide says. Once
every job is terminal, read the results of the succeeded jobs only, and report
any failed or cancelled job from its diagnostics.

## 5. Read the results

Once every job is terminal:

- Read each development sample's answers and grades, as
  [protected evidence, skills/shared/cli.md](../shared/cli.md#protected-evidence-and-comparisons)
  and [start an evaluation, skills/shared/cli.md](../shared/cli.md#start-an-evaluation) say. When any
  sample is held back, read per sample with `evaluate sample-results`, never
  unscoped `evaluate results`.
- Show one row per example: a short name, each repeat's score with its scale,
  graded or not, tokens, and one sentence on what the answer did.
- **Unscored runs** are not zeros. Refused (the skill wasn't invoked,
  `AllRubricsNotApplicable`), failed (`SkillFailed` or `Failed`) or ungraded
  (other `Excluded`, null scores, grading crashed). Explain them before the
  scores, keep them out of every mean. A sample unscored in every repeat is likely
  broken, not a skill failure: name it, say so in those words with the reason,
  and recommend fixing or replacing it with **Improve the evaluation**.
- **Variation.** Say whether scores differed across repeats. With identical
  scores, say variation wasn't observed rather than inventing a margin. A mean
  at or above 0.95 on a 0 to 1 scale leaves little room to show a gain.
- **Cost.** Write "Cost: not available, because the service returns no price"
  and the work covered, such as 3 examples × 3 repeats, 9 runs in 3 jobs. Never
  write zero, free or an estimate.
- **Run health.** When the user asks how a run went, its steps or its tool
  calls, read `evaluate diagnostics` once per job and report what it shows,
  such as tool-call success counts and average latency. An error such as HTTP
  404 means diagnostics are unavailable, not that the run failed: say the full
  steps aren't available.
- **Reports.** Give results in chat. Write a file only when the user asks,
  where they choose, and never include held-back samples.
- A score is a mean grade, not a success rate. A finished job isn't proof of
  quality.

## 6. Check the grading

Test each criterion's reasoning against the actual answer. Flag a pass that
accepted something the policy or task doesn't support, or a fail the answer
doesn't deserve. That's your observation, not the user's verdict. Offer the
user a review of the answers when their judgment would help; it's never
required.

## 7. Recommend the next action

Group what went wrong: tool or source failure, not graded, criterion may be unfair,
answer wrong. Explain the most useful next action and its evidence. Continue
authorized investigation or prepare a concrete proposal, following the shared
guide's decision and approval rules.

Carry the baseline job IDs, any known development and validation split, the
failures found and the user's decisions into the relevant skill. Keep unknown
decisions explicit.

## 8. Fix a criterion

When a criterion misjudged answers, propose one concrete edit, show it, and apply it
only after the user agrees, using the
[evaluation criteria commands, skills/shared/cli.md](../shared/cli.md#evaluation-criteria). Read it back.
Earlier scores aren't comparable after a criterion changes, so recommend a new
baseline (with cost approval).

## 9. Keep the split for later sessions

If the hold-back decision isn't saved yet, offer again to save it in the
[record, skills/shared/cli.md](../shared/cli.md#records-and-reports). Save only
with approval.

When something fails or state is uncertain, use
[troubleshooting, skills/shared/troubleshooting.md](../shared/troubleshooting.md).
