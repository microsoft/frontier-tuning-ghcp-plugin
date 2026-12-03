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
  belongs to frontier-tuning-setup.
---

# Frontier Tuning — Optimize

Read the shared guide, [references/GUIDE.md](references/GUIDE.md), with the `view` tool before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without running any `frontier-tuning` command.

Follow [references/cli.md](references/cli.md) for actual supported operations.

## Goal

Help the user **improve a capability with evidence**: find what fails, try one change at a time, measure it fairly, and decide whether to keep it.

## Typical progression (adapt to the request)

1. **Start from evidence.** Find the baseline in this conversation or the environment's `evaluate list`, and the split in the [hold-back record, references/GUIDE.md](references/GUIDE.md#protected-evidence-and-comparisons). Without a usable baseline, recommend one through Evaluate, but keep preparing. If scores are at the ceiling or the criteria look lenient, say tuning can't show a gain and recommend improving the evaluation first.
2. **Diagnose.** Identify the problem from authorized evidence, distinguishing observations from hypotheses.
3. **Propose one change.** Show it in full, say what it should improve and what must stay the same. Choose the lightest lever that fits: edit instructions first; a refinement job (`skills refine start`) when several failures share a cause; an inference strategy (BestOfN, TreeSearch) when answers vary; fine-tuning (`tune start`) only when instruction changes plateau and there is `Training` data. Strategies, refinement and fine-tuning are paid.
4. **Apply and measure.** Apply only after agreement, and read it back. Re-run the same samples, criteria, repeats, model and strategy as the baseline, except for the thing under test, with cost approval.
5. **Compare and recommend.** Compare matched results per sample and name every sample that got worse, especially safety or boundary failures. Report the difference with its spread across repeats, or say a single repeat leaves the spread unmeasured, and state the limits of the evidence. If the criteria or samples changed between runs, report both scores but no difference. Recommend keep, restore (`skills versions rollback`), try something else or stop, with the reason; stopping is always an option.

## Rules that keep tuning honest

- **Samples per lever.** Refinement and fine-tuning learn from `Training` samples only, never from development `Evaluation` or held-back samples. Fine-tuning needs at least 11 `Training` samples; with fewer, help prepare data instead.
- **Held-back samples** stay out of every change and training run. Use them once, at the end, to confirm the kept version. Read per-sample results only as [protected evidence, references/GUIDE.md](references/GUIDE.md#protected-evidence-and-comparisons) allows.
- **Accepted criteria.** Before a tuning or evaluation run, follow [evaluation criteria, references/GUIDE.md](references/GUIDE.md#evaluation-criteria).
- **Separate, verified writes.** Capture the current skill before a change, make each write its own step and read it back. Before restoring, check the skill still matches what you applied; if someone edited it since, ask first.
- **Read what actually ran.** Before reporting a strategy or tuning run, read the job itself for the strategy or model it used, including any fallback to Simple.
- **No change is a result.** A refinement that proposes nothing is "finished, no change proposed"; apply nothing.

## Judgment and completion

- Recommend three matched repeats when the user wants to know whether a difference holds; fewer repeats limit the claim, they don't forbid one.
- When the user changes a plan, show the full revised plan and ask again.
- When a kept version meets the goal, recommend publishing it with `frontier-tuning-deploy`; changed criteria or samples need a new baseline through Evaluate.
- Finish with what changed, what the evidence supports, what remains uncertain, and the recommended next action.