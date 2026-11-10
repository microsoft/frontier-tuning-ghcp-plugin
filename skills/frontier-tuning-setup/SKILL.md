---
name: frontier-tuning-setup
description: >-
  Start Frontier Tuning and prepare skills, agents or workflows for their
  first evaluation. Use for getting started or getting Frontier Tuning ready,
  tuning requests that name no stage and resume no existing work, such as
  'help me tune my agent', creating or configuring ALE/RLE environments,
  drafting, reviewing or editing instructions, samples and rubrics before an
  evaluation, requesting Contributor input, inviting SMEs, finding, reviewing,
  adapting or saving SME contributions,
  checking whether setup is ready for evaluation,
  checking environment readiness before a baseline, and exploring
  available environments or Frontier Tuning
  capabilities. Also for troubleshooting when Frontier Tuning isn't working: 'diagnose my
  setup', 'fix my Frontier Tuning setup', 'is my plugin up to date' and
  'collect a support report'.
---

# Frontier Tuning Setup

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), before acting, including when the user
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

## Explain or get started

For capability or getting-started questions, follow
[intent and value, skills/shared/conversation.md](../shared/conversation.md#intent-and-value)
instead of beginning preparation. When the person chooses preparation, use the
Setup goal below. For other work, follow
[Move between stages, skills/GUIDE.md](../GUIDE.md#move-between-stages).

<a id="complete-setup-for-evaluate"></a>

## Setup goal

Understand what the user wants to accomplish and help them prepare what they
need through [conversation, skills/shared/conversation.md](../shared/conversation.md),
such as tuning skills, rubrics and samples. Finish when the agreed preparation
is in place and the user understands what is ready or pending.

Setup's decision points include the goal and target ALE, where new material
starts, each sample's Evaluation or Training role, and whether to run an
offered readiness check and what to do after it. [Draft material](#draft-material)
covers where new material starts. Follow
[decision checkpoints, skills/shared/conversation.md](../shared/conversation.md#decision-checkpoints)
for each decision point.

Use the [domain model, skills/shared/domain-model.md](../shared/domain-model.md)
to understand ALE resources and their relationships before assessing preparation
or completion. Use
[environment operations, skills/shared/environment-operations.md](../shared/environment-operations.md#save-resources)
to save and verify accepted resources within the requested scope.

A tuning request that names no stage and resumes no existing work, such as
"help me tune my agent", starts here. Clarify the goal from known context, and
read ALE resources only when the chosen work needs them.
For the next requested activity, follow
[Move between stages, skills/GUIDE.md](../GUIDE.md#move-between-stages).

## Draft material

Help the user prepare the material their goal needs, incrementally, and keep
their own choices and additions open throughout refinement. Agree the starting
point for new material through
[Agree how to author, skills/shared/conversation.md](../shared/conversation.md#guide-the-conversation).
For a starting-point proposal, recommend a Frontier Tuning service capability
where one exists for the material, and offer the user's own material or a
Copilot draft as alternatives.
Before recommending a service capability, read the
[service authoring capabilities](references/service-authoring.md) for what it
does and accesses, and disclose that access with the recommendation, then ask
which starting point to use, as
[proposal review, skills/shared/conversation.md](../shared/conversation.md#review-a-proposal) describes. If the
service cannot meet the request, explain the limitation and agree on an
alternative. Explain where suggestions came from or how they were made.

For service-suggested instructions, read
[candidate comparison](references/tuning-skill-design.md#service-instruction-candidates)
before asking which starting point to explore.

## Choose relevant guidance

| Need | Read |
| --- | --- |
| Understand ALE resources and their relationships | [Domain model, skills/shared/domain-model.md](../shared/domain-model.md) |
| Use production examples, organizational knowledge or other authorized sources | [Work context, skills/shared/work-context.md](../shared/work-context.md) |
| Design initial tuning-skill instructions | [Tuning-skill design](references/tuning-skill-design.md) |
| Prepare or review samples and expected outcomes; preserve or generate initial rubrics | [Samples and rubrics](references/samples-and-rubrics.md) |
| Find, create, import or configure an ALE; check tools and access | [Environment operations, skills/shared/environment-operations.md](../shared/environment-operations.md) |
| Save or update accepted content and verify the complete result | [Resource saving, skills/shared/environment-operations.md](../shared/environment-operations.md#save-resources) |
| Ask for Contributor input when a question or evidence gap would benefit from it | [Request input](#request-contributor-input) |
| Prepare, send or recover a requested SME invitation | [SME invitations, skills/shared/sme-invitations.md](../shared/sme-invitations.md) |
| Find, review, adapt or save selected SME input through scoped search, files or links, including existing ALE resources and complete bundles | [Contribution review](references/sme-contributions.md) |
| Review SME feedback on an existing saved skill, including instruction-only or rubric-only proposals | [Saved-skill feedback](references/sme-contributions.md#review-saved-skill-feedback) |
| Prepare the CLI or use exact commands and output contracts | [CLI, skills/shared/cli.md](../shared/cli.md) |
| Frontier Tuning isn't working on this computer, fix the setup, or collect a support report | [Troubleshooting, skills/shared/troubleshooting.md](../shared/troubleshooting.md) |

## Request Contributor input

Contributor names the collaboration persona, not the ALE's `contributor`
access role. An SME can participate without an invitation or a new grant.

When another person's expertise would help a concrete question or gap, offer
to draft a focused request. Reuse the purpose, selected ALE and relevant
resource IDs or revisions already known; leave an unknown target unspecified.
This option needs neither a new ALE nor a completed baseline. If the person
declines, continue the agreed work without repeating the offer.

After agreement, prepare an unsent request in chat for the person to share.
Include only the selected question and approved context, following
[work context, skills/shared/work-context.md](../shared/work-context.md).
Name the selected material the recipient would need; a link or ID proves no
access. Keep private working notes and raw data out. A draft is not delivery
or a grant. When the person asks to send an invitation, including a direct
invitation request, follow
[SME invitations, skills/shared/sme-invitations.md](../shared/sme-invitations.md)
before preparing an operation. That route checks whether the installed CLI
supports the requested purpose; drafting alone never selects it. Missing
dispatch capability leaves the request unsent and does not block
[reviewing supplied input](references/sme-contributions.md#choose-the-input).

<a id="finish-focused-work"></a>

## Review setup

A question, plan, instruction draft, resource edit or empty-ALE request ends at its
requested outcome. Apply [CLI readiness, skills/shared/cli.md](../shared/cli.md#readiness)
when the requested work needs the CLI. Resolve an ALE when it needs service
resources. A draft or edit about an existing resource needs its current saved
state.

For task-based creation, use [ALE creation, skills/shared/environment-operations.md](../shared/environment-operations.md#create-an-ale)
for the target decision and [proposal review, skills/shared/conversation.md](../shared/conversation.md#review-a-proposal)
for the proposed direction before persistence. An explicit empty-ALE request
finishes with the verified empty environment.

Read [Environment readiness](references/environment-readiness.md) for a requested
check of saved materials, or as Setup nears completion with the needed materials
saved in the environment. At that handoff, help the user decide whether an
advisory check could reveal immediate improvements before moving on.
