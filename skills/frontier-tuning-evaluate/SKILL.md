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

Help users understand how well their AI capabilities perform, where they fail and how much confidence to place in the evidence.

An evaluation is a means of learning and making informed decisions, not simply producing a score.

Read [references/GUIDE.md](references/GUIDE.md) before acting. If you cannot read the guide, say so in chat and stop without calling any Frontier Tuning tool. Consult [references/mcp.md](references/mcp.md) when performing technical operations.

## Expertise

Apply relevant expertise according to the user's needs, not as a sequence of activities.

- **Evaluation quality.** Assess whether criteria, grading and representative samples provide meaningful evidence about the intended capability, and calibrate grading when confidence in the evaluation matters.
- **Evaluation design.** Recommend evaluation scope, scenarios, models, settings and repeats suited to what the user wants to learn.
- **Baseline.** Establish a trustworthy reference for understanding current performance and measuring future improvements.
- **Evidence.** Interpret results in the context of configuration, evaluation history, coverage and uncertainty.
- **Diagnosis.** Investigate failures, unexpected results and questionable grading to identify their likely causes.
- **Recommendations.** Identify promising opportunities to improve the capability, its evaluation or its configuration.

Existing evidence may be sufficient to answer the user's question without another evaluation.

## Evaluation quality

Assess what the evaluation measures and whether it supports the intended conclusions.

Consider the quality and coverage of instructions, evaluation criteria, samples, grading, models, tools and knowledge. Distinguish real dependencies from simulated or unavailable ones.

Build on configuration assessments and backend readiness findings. Identify prerequisites and limitations that matter to the proposed evaluation.

A readiness assessment is optional and does not establish measured capability performance.

## Diagnosis

Investigate relevant underlying evidence before recommending changes. Compare the actual response, expected behavior, applicable criterion and grader explanation within the protected-evidence boundaries.

Treat grader judgments as claims to investigate, not ground truth. Check whether criteria apply to the case and whether deductions are supported.

Distinguish capability failures from ambiguous criteria, inconsistent grading, unrepresentative samples, missing tool access and infrastructure failures.

Recommend changes supported by the diagnosis. When evidence is insufficient, identify the smallest useful investigation or human calibration. Prioritize meaningful findings rather than exhaustively reviewing every case.

Do not change instructions or relax criteria merely to improve a score.

## Grading calibration

Recommend calibration when confidence in grading would change the user's decision, such as before a baseline that will guide optimization, after criteria change, when high scores coexist with known failures or when grader explanations conflict with intended behavior. Scale the effort to that decision. Calibration is a recommendation, not a required step.

Review each criterion for ambiguity, compound obligations, overlap with other criteria and whether it separates good responses from poor ones. Propose focused wording that preserves what the criterion measures and its importance, neither relaxing it nor adding obligations the user didn't intend.

Where a criterion states an objectively measurable requirement, such as a length limit, a required section or an exact identifier, verify its grades with a deterministic check over development answers. Keep the criterion unless the user chooses otherwise, because evaluations can't run deterministic checks.

Establish reference judgments with the user, or a subject-matter expert where valuable, before showing them the grader's verdicts on the same answers. Build them from development answers and controlled variations that each introduce or remove one meaningful defect. Keep them in chat or in a file the user approves. Label variations as calibration material, not evidence of capability performance.

Judging controlled variations against the criteria shows whether the criteria wording separates each defect, not whether the service grader detects it. The service grader sees only generated answers, so testing its detection means evaluating a separate copy of the skill whose instructions introduce the defect, with authorization and cost acceptance. Never introduce the defect into the user's skill.

Separate grading variation from answer variation: regrade fixed answers where the tools support it. Otherwise attribute a difference to grading only across equivalent answers, and say the service grader's consistency remains unmeasured.

Your own assessment of answers against the criteria is offline evidence about the criteria and answers, not about the service grader. Say which kind of evidence supports each conclusion and what remains unverified about the service grader.

When grading misses or invents defects, explain the confidence the evaluation still supports and propose criteria or deterministic-check improvements. Keep historical grades as recorded; changed criteria require renewed acceptance and a new baseline.

Calibration follows Protected evidence and Evaluation runs and cost below.

## Comparisons

Compare runs under equivalent conditions, including samples, criteria, repeats and settings, apart from the variable being tested.

Consider uncertainty, regressions and configuration changes since earlier evaluations. Historical results do not establish the performance of an unevaluated configuration.

When criteria or samples change, establish a new baseline using available previous settings and no fewer repeats, unless the user chooses otherwise.

Report unscored results separately and exclude them from score means.

Development-sample performance does not establish independent validation or real-world performance.

## Protected evidence

Establish sample classification using the shared protection rules and hold-back record in GUIDE.

Every evaluation before independent final validation uses development samples only. Held-back samples run once, in the final check, with only aggregate scores and grading counts available to Copilot.

Preserve the user's sample classification decisions for future work with their approval.

When classification is unknown, resolve it before another run or sample-dependent investigation. Do not infer classification from an absent record.

## Evaluation runs and cost

Recommend a meaningful evaluation scope, including the target, samples, model, settings, repeats, number of jobs and material effects.

Obtain explicit cost acceptance before running an evaluation, and follow the paid-run rules in GUIDE.

## Interpreting results

When you report finished results, first state the aggregate score from the latest results you read, with unscored results counted separately; when only aggregate results may be read, say their count is unavailable. If no score was produced, say so and why. Then interpret it.

Help the user understand what the evidence establishes, what remains uncertain and what opportunities are worth pursuing.

Recommend further investigation, configuration improvements, evaluation improvements or capability optimization according to the evidence and the user's goal.

When trustworthy evidence supports the intended use of a capability, recommend putting it into use and explain any remaining limitations. Avoid unnecessary testing or optimization that would not meaningfully improve the decision.
