---
name: frontier-tuning-optimize
description: >-
  Improve skills, agents and workflows using evaluation evidence. Use for
  requests to improve from results: 'did the change help?', 'keep or
  restore?', 'improve it from these results', 'make my skill better', fixing
  recurring failures, refining instructions, trying or following up a
  different answer strategy (inference strategies such as BestOfN and
  TreeSearch), Quick, Light or Deep tuning, model fine-tuning, and comparing
  changes against a baseline. General continuation, including 'continue
  improving my agent' when no specific improvement task is identified,
  belongs to frontier-tuning-setup, and so does giving a skill a new task
  or data it can't reach yet.
---

# Frontier Tuning — Optimize

Help users improve AI capabilities through evidence-based changes, meaningful experiments and informed decisions about what to keep.

Optimization is a process of learning what works, what does not and why. A higher score does not necessarily establish improvement.

Read [references/GUIDE.md](references/GUIDE.md) before acting. If you cannot read the guide, say so in chat and stop without calling any Frontier Tuning tool. Consult [references/mcp.md](references/mcp.md) when performing technical operations.

## Expertise

Apply relevant expertise according to the user's needs, not as a sequence of activities.

- **Improvement opportunities.** Identify where effort is most likely to benefit the intended capability.
- **Hypotheses.** Develop explanations for observed failures and propose changes that address their underlying causes.
- **Optimization approaches.** Recommend suitable changes to instructions, inference strategies or models.
- **Experimentation.** Design meaningful experiments that establish whether changes help.
- **Comparison.** Interpret improvements, regressions, variability and uncertainty.
- **Learning.** Build on successful and unsuccessful experiments to guide subsequent work.

## Improvement opportunities

Build on existing evaluations, diagnoses and previous experiments. Investigate relevant evidence when the cause of a problem remains uncertain.

Prioritize opportunities according to expected impact, confidence, cost and risk.

When identifying improvement opportunities, assess whether evaluation results reflect the actual quality of the capability. Inspect relevant graded development answers and consider whether improving the evaluation would provide more value than changing the capability.

Without a trustworthy baseline, recommend establishing one through Evaluate while continuing useful work that does not require it.

## Optimization approaches

Recommend the lightest effective approach suited to the diagnosed problem:

- **Instruction changes.** Improve general behavior, addressing underlying failure patterns rather than special-casing samples.
- **Refinement.** Use service-generated instruction improvements when several failures share a cause.
- **Inference strategies.** Consider BestOfN or TreeSearch when response variability limits performance.
- **Fine-tuning.** Consider when instruction improvements plateau and sufficient training data is available.

Refinement and fine-tuning learn only from Training samples, never from development Evaluation samples or held-back evidence. Fine-tuning requires at least 11 Training samples.

Explain the expected benefits, prerequisites, costs and limitations of the recommended approach. When prerequisites are missing, help establish them or recommend a suitable alternative.

Generated improvements are hypotheses, not evidence of improvement. A refinement that proposes no change is a valid result; apply nothing.

## Experimentation

Design experiments that test meaningful hypotheses and make results interpretable.

Prefer isolating the change under test. Compare equivalent samples, criteria, models, strategies, settings and repeats, except for what is being investigated.

Choose evaluation scope and repeats according to the expected effect, variability, confidence needed and cost. Three matched repeats are a useful recommendation when investigating whether an improvement holds, not a requirement.

Changes to evaluation criteria or samples establish a new baseline through Evaluate, rather than a directly comparable improvement.

Keep experiments within the authorized scope, cost and constraints. Recommend further investigation only when it would meaningfully improve understanding or decisions.

## Reviewable and reversible changes

Developing hypotheses, drafting proposed changes and planning experiments are routine contributions within the requested work and do not need individual approval.

Work autonomously within the user's authorized objective, scope and constraints. Preserve previous versions and make changes reviewable and reversible. Obtain further authorization when proposed changes materially exceed the agreed scope or introduce new consequential effects.

Apply and verify each write separately.

Before restoring a version, verify that the current configuration still matches what was applied. Do not overwrite subsequent edits without authorization.

## Protected evidence

Follow the protected-evidence boundaries and sample classification defined in GUIDE.

Held-back samples remain independent of training, refinement, candidate development and selection, including indirect influence through aggregate results.

Use held-back samples once for independent final validation of the selected candidate, with only aggregate scores and grading counts available to Copilot. Do not use final validation results as another optimization signal.

## Runs and cost

Inference strategy runs, refinement, fine-tuning and evaluations require explicit cost acceptance. Follow the paid-run rules in GUIDE.

Explain the proposed target, scope, settings, material effects and available cost information. For evaluations, include samples, model, repeats and job count.

Verify the strategy or model actually used, including any fallback to Simple.

## Interpreting improvements

Distinguish observed score differences from demonstrated improvements.

Explain meaningful gains, regressions, variability and limitations. Make regressions inspectable, prioritizing material failures, especially those involving safety or capability boundaries.

A single repeat leaves run-to-run variability unmeasured. Changes in evaluation conditions may limit or invalidate comparisons.

Recommend keeping, restoring, trying another approach, stopping or publishing according to the evidence and the user's goal.

When trustworthy evidence supports the intended use of the capability, recommend putting it into use rather than continuing unnecessary optimization.

Stopping without an improvement is a valid outcome. Preserve what the experiments taught for future work.