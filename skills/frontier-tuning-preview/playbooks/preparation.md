# Preparing an Agent Learning Environment

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

**Outcome:** useful instructions and selected quality checks saved within the
requested task, followed by one agreed trial request or meaningful evaluation samples.

For an SME skill/rubric pair supplied through attachments, links/paths or a
requested scoped search, use
[contribution review](../references/authoring.md#knowledge-and-provided-expertise). Its requested
outcome ends at reviewed, verified saving; do not add a trial or samples.

## Session contract

| Contract | Requirement |
| --- | --- |
| Entry | A goal, a resource request, or a specific gap in existing content |
| Evidence | Conversation, selected sources and relevant existing resource fields |
| Next decision | Resolve a consequential business gap, draft routine details, and save the requested resources |
| Exit | Verified saved content and progress toward the requested evaluation, or a real blocker |

1. Learn the business process: inputs, desired actions, exceptions and success.
   Reuse context and ask only about consequential gaps. A goal is enough to
   start; do not demand complete instructions, criteria or machine fields.
2. Draft instructions from the business process and preserve exact owner-supplied
   quality checks. When checks are missing, recommend Rubric generation from
   the full saved instructions, then review and save the selected candidates.
   Do not generate from a short picker summary or rewrite the skill to fit it.
   Preserve owner policy, exact wording and canonical cases. Use selected
   [WorkIQ sources](../references/workiq-authoring.md) when relevant; research
   access is not runtime access or permission to share material elsewhere.
3. For edits, read the exact resource and preserve unrelated fields. Follow
   [instruction-field semantics](../references/cli.md)
   and [knowledge references](../references/authoring.md).
4. Save useful instructions and quality checks without waiting for samples or
   a finished retrieval integration. Carry the agreed task through normal
   Copilot/host/service permissions. Do not ask again for each resource,
   call or bookkeeping step.
5. Prepare representative sample prompts
   when a graded evaluation is requested. Put
   reusable procedure in the skill, facts in context/tools and judgments in
   rubrics. Exercise the intended entry point; supplied facts do not replace a
   requested mailbox/retrieval workflow without agreement.
6. Read back the saved fields and associations quietly. Show the actual
   skill and checks in chat, then continue
   toward the agreed [first trial or evaluation](evaluation.md#choose-what-to-learn).

Use [authoring](../references/authoring.md) for exact resource formats. Show
substantive choices, not an internal questionnaire. When the person asked
Copilot to author details, those details remain agent-authored unless actually
reviewed; do not manufacture human-review flags.

## Check the next action in chat

A skill-only save needs its instructions and required rubrics, not filler
samples, a complete dataset or a tool-catalogue read. A sample save needs the
intended prompt/role and exact skill/rubric associations. An evaluation needs
eligible samples, required inputs/tool path and supported settings.

Check a tool only when the selected next action needs it. Then keep registration,
enablement, readable schema and actual invocation distinct; use bounded reads
or exact tools, not an assumed complete default catalogue.

Use [tuning flows](tuning-flows.md) only when an optional recipe fits.
Do not invent a universal sample minimum, 32/8 split or calibration prerequisite.
Fine-tuning is the one reviewed provider gate: the service requires 11+
Training samples ([sample minimum](model-tuning.md#training-sample-minimum)).
Initial criteria can be assessed from the first evaluation. Keep controllable
behavior, tool outcomes and unexercised paths distinct. Never create external
business data or broaden the case merely to satisfy readiness.

## Population and import branches

Author through the [CLI contract](../references/cli.md):
`skills create --file "<skill.md>"` takes the full `## Prompt` and exact checks
in `## Rubrics`; `samples create` and `samples upload` save associated samples.
Keep every instruction and criterion intact.

The former preparation/population helpers are not the route. Preserve actual
IDs, bindings and read-back. Do not require a local preparation draft,
tool-catalogue read or review flag before authoring.

Create and read back the skill/rubrics before binding associated samples.
`skills create` updates an existing same-name skill. Read first, then use
`skills update "<skill-id>"` for an intended edit or choose a distinct name.
Review any explicit request for `--allow-duplicate-name` and its ambiguity.
Changed knowledge lists and partial uploads need honest
impact/outcome handling. Missing IDs cannot be inferred from counts. Unknown
actual effects are recovered by exact reads, not silent replay. If a create
returns an unexpected result, read `samples list` for the exact ALE; do
not create or delete a diagnostic sample without asking
([why](troubleshooting.md#a-paid-run-failed-partly-failed-or-looks-unexpected)).

For requested tool-source changes, preserve the source's actual callable impact;
see [resource management](../references/cli.md). New external
sharing, a mock substitution or tunnel exposure can be a material choice.
They are not prerequisites to an unrelated skill save.

Bulk import has different effects from adding resources. The current CLI import
creates a new ALE from a supported export bundle. Review its contents and
creation scope before proceeding; repeated imports create further environments.

Keep final validation samples out of every earlier skill/rubric refinement and
training step. Calibration cases exposed to any of those operations are
optimization inputs, not independent holdouts. After changed criteria,
establish a fresh comparison baseline and
check [binding continuity](../references/evidence.md).

**Return:** the ready-to-run summary in [Setup](define.md#3-show-what-is-ready):
saved instructions/checks, selected examples and information/tools, proposed
evaluation and actual blockers. Use the shared cost-acceptance choice before
paid generation or evaluation, not another approval for routine setup saves.
