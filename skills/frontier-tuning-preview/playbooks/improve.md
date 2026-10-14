# Optimize: understand, change, evaluate and decide

**Outcome:** an observed comparison and an explicit retained version or
unresolved decision. Use the [conversation contract](../references/conversation.md)
for questions, cost acceptance and short stage/status updates.

## 1. Understand results and choose a change

Reuse the reviewed [Baseline](evaluate.md) and its human next-step decision,
or inspect an explicitly requested standalone experiment's identified result.
Name the concrete failure or resource-use goal. Show one proposal and what
must stay the same. Ask the person about a material unresolved choice,
not whether to repeat routine bookkeeping.

| Proposed change | Procedure |
| --- | --- |
| Clear local instruction correction or provider refinement | [Skill tuning](skill-tuning.md) |
| Incorrect quality checks or examples | [Rubric tuning](rubric-tuning.md), then a fresh baseline |
| Required tools or knowledge | Supported [CLI](../references/cli.md) and [authoring](../references/authoring.md) route |
| Inference strategy | [Harness tuning](harness-tuning.md) |
| Model weights | [Model fine-tuning](model-tuning.md) |

Call model-weight work "model training" or "fine-tuning", not just "making
a change". A direct instruction edit remains valid without a provider
refinement job. Quick/Light/Deep recipes are optional.

## 2. Apply and evaluate the accepted plan

Before writing, preserve all fields the change can affect: prompt, name,
description, checks, knowledge, enabled state and relevant model/tool settings.
Explain affected shared state and any unavailable restore. A promise to keep
the accepted version untouched requires a supported isolation mechanism.
An in-place edit alone does not provide that isolation.

Show the instruction diff or exact proposed operation. When the plan includes
paid refinement, training or follow-up evaluation, obtain its cost-acceptance
choice before starting that plan. Keep sample IDs/roles, settings and accepted
scope together. Read back changed and preserved fields after application.

Evaluate the same examples, checks and relevant configuration with the same
repeat count; only the intended changed dimension differs. Use
`evaluate compare` and underlying sample results. Changed checks/cases require
a new baseline, preserving earlier results without an old-score uplift claim.
Keep final validation separate from development feedback.

## 3. Adopt and use, or loop back

This is **Review & decide**, not automatic acceptance after a higher score.
Show a small before/after comparison, corrected failures, regressions, coverage
and measured variation. Explain unknowns and observed usage without invented
prices or savings. Ask whether the revised answer is actually better when
that review has not already been supplied.

Use the native result choices from the conversation reference:
**Keep this version**, **Restore the previous version**, or **Review more detail**.
Offer only supported options and explain any collateral effects.
Wait for the human decision before another round or a deployment handoff.
Automatic command permissions and prior cost acceptance do not select a result.

- Keep: read the retained state, record the decision and identify the next
  baseline. A satisfactory unchanged version is also valid.
- Restore: re-read current state before writing and preserve detected
  intervening edits for a new decision. A prompt-only restore can use
  `skills update "<skill-id>" --prompt "<original-prompt>"`, followed by
  read-back. This has a concurrent-write race window. Restore other changed
  fields through their own verified route; report partial/unsupported
  restoration rather than claiming the whole configuration was restored.
- Review more detail: inspect existing evidence first. More paid runs require
  a new plan and cost selection.

Stop at the agreed goal, limits or the person's request. An unclear result
can remain unresolved; it does not force keep or restore. Further optimization
starts with understanding the next gap. A retained satisfactory version can
proceed to [Deploy](deploy.md), which has a separate choice.
