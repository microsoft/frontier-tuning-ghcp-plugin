---
name: frontier-tuning-optimize
description: >-
  Improve skills, agents and workflows using evaluation evidence. Use for 'did
  the change help?', making a skill or agent better, fixing recurring
  failures, refining instructions, trying inference strategies such as BestOfN
  and TreeSearch, Quick, Light or Deep tuning, model fine-tuning, comparing
  changes against a baseline, and deciding whether to keep or restore a
  version.
---

# Frontier Tuning Optimize

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), before acting, including when the person
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

This skill owns the **Optimize** stage. It turns evaluation evidence into one
change aimed at the cause of a problem, measures that change against the
baseline and ends with the person's keep, restore or review decision.

Before evaluation, native inference, provider refinement, model fine-tuning or
provider generation of rubrics or samples, read and follow
[cost disclosure and human approval, skills/shared/cost-acceptance.md](../shared/cost-acceptance.md).
Read-only comparisons and local instruction drafting do not need that contract.

## Where people start

- After reviewing an evaluation, with a problem to fix.
- With a changed version to compare against its baseline.
- With a narrow question about results they already have, such as why a
  sample regressed.
  [Answer it from those results](references/optimization.md#answer-a-narrow-question).
- With a direct request to make something better, before any results exist.
  Establish what they want improved and what they have seen; when the skill
  can be found, read its existing evidence first. Then find or recommend the
  baseline evidence.
- With a named technique: an instruction edit, a refinement job, an inference
  strategy, a bounded climb or fine-tuning.

From any start, look for the Evaluate record as
[reading the record, skills/shared/evaluate-record-reading.md](../shared/evaluate-record-reading.md)
says before naming a baseline or proposing a change. Do this in a new session
too, and even when you named a baseline in an earlier turn. If this
conversation announced an Evaluate report and record whose save is still
pending, not declined, return to the `frontier-tuning-evaluate` skill, which
saves or skips them under its own rules, then continue here.

## Judgment points

- **Cause before change.** Show the evidence for the cause, then one proposed
  change, what it should improve and what must stay the same.
- **Matched comparison.** Compare the same examples and checks, and report
  regressions and uncertainty beside any gain. At the comparison turn, re-read
  [keep, restore or review](references/optimization.md#keep-restore-or-review)
  and the files it says to read before comparing, even if read earlier.
- **Held-out validation.** Keep final validation examples out of every earlier
  refinement and training step.
- **The person decides.** Carry out only the accepted scope, and stop at the
  agreed goal or limit, on an uncertain result or when the person asks. Never
  add experiments just to produce an improvement.

## References

| Need | Read |
| --- | --- |
| Understand the result, choose a change, compare and decide | [Optimization](references/optimization.md) |
| The report of what was tried, its name and contents | [Optimize report](references/optimize-report.md) |
| The baseline, noise, labels and validation samples from Evaluate | [Reading the record, skills/shared/evaluate-record-reading.md](../shared/evaluate-record-reading.md) |
| Before comparing: matched runs, the noise band and delta labels | [Compare runs, skills/shared/evidence.md](../shared/evidence.md#compare-runs) |
| The Evaluate record's file, fields and run history | [Evaluate record, skills/shared/evaluate-record.md](../shared/evaluate-record.md) |
| Instruction edits, refinement jobs, Light and a bounded hill climb | [Skill tuning](references/skill-tuning.md) |
| Inference strategies, comparisons and Quick | [Inference](references/inference.md) |
| A requested native trial of one request and its recovery | [Native trials, skills/shared/native-trial.md](../shared/native-trial.md) |
| Fine-tuning, a tuned model's use and Deep | [Model tuning](references/model-tuning.md) |

Quick, Light and Deep are optional recipes, not stages or a ladder.

## Hand off

Carry the context the guide lists under
[Move between stages, skills/GUIDE.md](../GUIDE.md#move-between-stages). A retained
satisfactory version can continue with the `frontier-tuning-deploy` skill,
which asks for its own publication approval. Changed checks or examples need
a fresh baseline through the `frontier-tuning-evaluate` skill, as
[changed checks or examples](references/optimization.md#changed-checks-or-examples)
says. Keeping the current version without publishing, or stopping without a
change, is a valid end.
