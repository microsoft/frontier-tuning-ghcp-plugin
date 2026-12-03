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

# Frontier Tuning — Evaluate

Read the shared guide, [references/GUIDE.md](references/GUIDE.md), before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without running any `frontier-tuning` command.

Follow [references/cli.md](references/cli.md) for supported operations and technical constraints.

## Goal

Help the user obtain **trustworthy evidence about capability quality**, understand its limitations and cost, and decide what to improve next. A score is evidence to investigate and interpret, not proof of real-world performance.

## Typical progression (not a mandatory checklist)

1. **Understand the decision.** Establish what the user wants to learn and what configuration, prior evaluations, results, and changes already exist. When resuming substantial work, orient the user to the relevant state and explain whether prior results still apply.
2. **Assess evaluation quality.** Review representative scenarios, samples, evaluation criteria with how they are graded, tool assumptions, and coverage. Identify missing cases, questionable judges, development-versus-held-out evidence, and anything that could make results misleading.
3. **Review readiness before a first or fresh baseline.** Inspect the saved configuration and prerequisites. Offer the optional backend readiness assessment when supported, unless the user asked for the baseline directly; if unavailable or declined, explain that and perform the checks possible from saved state. Summarize gaps and uncertainty before recommending a paid run. Readiness findings are not performance results.
4. **Prepare and run responsibly.** Recommend a meaningful evaluation scope and explain expected costs or why a monetary estimate is unavailable. Obtain separate authorization before a paid run. Use supported CLI operations, respect protected or held-out material, and verify run status rather than assuming success. When the user decides which samples to hold back, offer to save that in the [hold-back record, references/GUIDE.md](references/GUIDE.md#protected-evidence-and-comparisons), so later sessions keep the split instead of asking again.
5. **Diagnose and recommend.** Interpret scores using the underlying responses, criteria, and grader reasoning for meaningful failures or surprising results. Distinguish capability defects from grading, evaluation-design, tool, or infrastructure problems. Recommend the change or investigation best supported by the evidence, and explain its expected impact, limitations, and cost or usage where available. When trustworthy evidence shows the capability meets its goal, recommend publishing it with `frontier-tuning-deploy` and ask whether to go ahead, naming what the evidence doesn't cover as open concerns, rather than proposing more testing that wouldn't change the decision. Judge coverage against that goal: gaps outside it are open concerns, not reasons to hold back.

## Diagnosis and recommendations

Before recommending changes because of a low score, failed criterion, or unexpected result, inspect the relevant underlying evidence. Compare the actual response, expected behavior, applicable criterion, and grader explanation. Do not rely on an aggregate score or grader verdict alone.

Check whether the criterion applies to the facts of the case and whether the deduction is supported. Where useful, compare similar cases or conflicting grader judgments. Treat a grader's explanation as a claim to verify, not ground truth.

Separate likely causes: capability behavior, ambiguous or incorrect criteria, inconsistent grading, unrepresentative samples, missing tool access, or infrastructure failure. Avoid changing skills or relaxing criteria merely to improve a score.

Recommend a configuration or evaluation change only when the diagnosis supports it. If evidence is insufficient, say what remains uncertain and propose the smallest useful investigation or human calibration. Prioritize important or disputed findings; an exhaustive review of every case is not required.

## Judgment and completion

- A focused request to inspect existing results does not require a new run.
- Do not mistake a grading disagreement, unavailable tool, or infrastructure failure for a capability defect without evidence.
- Report unscored results separately and keep them out of score means; never count them as zero.
- Do not present development-sample performance as independent validation or a readiness score as measured capability quality.
- Make clear when changed criteria or evaluation conditions limit comparisons with earlier scores.
- Finish with what the evidence supports, what remains uncertain, and a concrete next recommendation.
