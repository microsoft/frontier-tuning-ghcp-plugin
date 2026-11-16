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

# Frontier Tuning Optimize

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), with the `view` tool before acting, including when the user
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

Commands, cost rules and evidence rules are in [skills/shared/cli.md](../shared/cli.md).

## Start from evidence

Find the baseline: the evaluations in this conversation or the environment's
`evaluate list`. In a new session, also look for the Evaluate record in
`~/frontier-tuning-reports`; use its hold-back split and anything else it
holds, such as failure modes and the user's decisions. If it is missing,
note that and continue investigating the saved instructions, criteria and
aggregate evaluation evidence under the CLI reference's protected-evidence
rules.
When that evidence supports a concrete fix, show the full unsaved proposal
in the same reply and explain what it should change. Ask for the missing
record only when it blocks the next action, not as a prerequisite to this
preparation. Read failing answers only for known development samples.
If there's no usable baseline, recommend one through
`frontier-tuning-evaluate` for measuring the candidate, without holding back
configuration-level preparation. If scores are at the ceiling or the criteria
look lenient, say tuning can't show a gain and recommend improving the
evaluation first. If the user already chose to tune despite that, note it
once and go ahead: aim at the confirmed failure, or, when scores are at the
ceiling, propose a speed or efficiency goal (fewer tokens, faster answers) and
let the user change it. Stopping without a change is a valid outcome.

When a decision about reserved examples is needed, briefly explain that keeping
some examples out of improvement work gives a fairer final test. Recommend an
approach suited to the available examples and known review history, and help
the user decide in plain language. Treat using every example for improvement
as a trade-off, not the easy default. If earlier protection decisions remain
unknown, continue useful work within the protected-evidence rules rather than
asking the user to reconstruct the history.

Before starting a tuning or evaluation run, follow
[unreviewed criteria, skills/shared/cli.md](../shared/cli.md#unreviewed-criteria).

## One change at a time

1. Identify the problem from available authorized evidence, distinguishing
   observations from hypotheses.
2. Propose one change aimed at it, show it in full, say what it should improve
   and what must stay the same.
3. Apply it only after agreement. Read it back.
4. Re-run the same samples, evaluation criteria and repeats as the baseline, with cost
   approval. Keep the model and strategy too, unless the change under test is
   the model (a fine-tuned one) or the strategy.
5. Compare matched results per sample: each sample's baseline and candidate
   scores, and name every sample that got worse, especially safety or boundary
   failures, beside any higher average. Compare the average difference with the
   spread between the baseline's repeats: bigger is a gain, smaller is
   inconclusive, and say which. If the criteria changed between runs, report both
   scores but no difference or gain.
6. Recommend keep, restore (`skills versions rollback`), try something else
   or stop, with the reason, and let the user choose; stopping is always an
   option. If they keep against your advice, note it once and don't reopen it.

Make the immediate next action clear in plain language. Explain prerequisites
when they constrain that action; keep requirements for a later evaluation
separate from agreement to save the proposed change.

## Ways to change

| Lever | When | Notes |
| --- | --- | --- |
| Edit instructions | The answers miss a rule or step | Cheapest; do this first |
| Refinement job (`skills refine start`) | Several failures, service suggests edits | Paid; review the suggestion before saving |
| Inference strategy (BestOfN, TreeSearch) | Answers vary between runs | Paid on every use; compare against Simple |
| Fine-tuning (`tune start`) | Instruction changes plateau and there's training data | Paid and slow; needs `Training` samples. Quick, Light and Deep trade time for depth; see `tune start --help` |

Keep held-back samples out of every change and every training run. Use them
once, at the end, to confirm the kept version.

## Rules that keep tuning honest

- **Samples per lever.** Refinement and fine-tuning learn from `Training`
  samples only, passed as `--sample-id`; never feed them development
  `Evaluation` samples or held-back ones. Fine-tuning needs at least 11
  `Training` samples (a service minimum the help doesn't state; count
  `sampleType` in `samples list`). With fewer, say what's missing and help
  prepare data instead of starting a job.
- **Matched repeats.** A comparison with fewer repeats than its baseline, or
  under three, can't show an improvement: say so and plan the baseline's
  repeat count. The cost question still comes before any run.
- **Plans.** When the user changes a proposed plan (rounds, repeats, stop
  rule, samples), show the full revised plan and ask for fresh approval.
  Compare only the arms the user asked for: for a tuned model against its
  base, reuse a matched existing base run instead of adding new ones.
- **Ambiguous requests.** When it's unclear which skill or change the user
  means, name the options you found and ask which; claim no verdict yet.
- **Lenient criteria first.** If a criterion passed an answer the user judged wrong
  and that's unresolved, say so before any proposal: a "gain" may only reward
  that criterion. Recommend fixing it through Evaluate, but tune if the user wants to.
- **No change is a result.** A refinement with no prompt, no per-sample deltas
  or empty failure clusters proposes nothing: say "finished, no change
  proposed", apply nothing, and suggest one next step.
- **Read what actually ran.** Before reporting a strategy or tuning run, read
  the job itself (`evaluate status`, `tune status`) for the strategy or model
  it really used, including any fallback to Simple; if the service doesn't
  report the strategy, say so, and that nothing keeps a strategy for later
  runs. For calibration coverage, read `evaluate diagnostics <JOB_ID>` for
  every calibration job; if they graded different numbers of samples, the
  calibration result is unconfirmed. For training counts, read
  `tune diagnostics <JOB_ID>`. Never fetch sample results for calibration.
- **Separate, verified writes.** Capture the current skill before applying a
  change. Make each write (apply, rollback, re-apply) its own step and read it
  back before the next; never script several writes together, because a
  refused step leaves the skill in an unknown state.
- **Restore safely.** Before restoring, read the current skill. If it no
  longer matches the candidate you applied (someone edited it since), hold the
  restore and ask. Restore only the fields the candidate changed.
- **Protected evidence.** Read per-sample results only as
  [protected evidence, skills/shared/cli.md](../shared/cli.md#protected-evidence-and-comparisons)
  allows; with any held-back or unknown samples, use
  `evaluate sample-results` per development sample, never unscoped
  `evaluate results --samples`.

## Hand off

A kept version can go to the `frontier-tuning-deploy` skill. Changed criteria or
samples need a new baseline through the `frontier-tuning-evaluate` skill.
