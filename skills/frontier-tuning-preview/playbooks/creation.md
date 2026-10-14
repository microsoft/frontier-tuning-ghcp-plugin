# Creating an Agent Learning Environment

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

**Outcome:** the requested new ALE is observed, then the agreed resource work
continues. A prepared request is not a created environment.

## Session contract

| Contract | Requirement |
| --- | --- |
| Entry | The person wants a new ALE, not merely a new conversation or an existing ALE opened |
| Evidence | Intended account, supported creation path, exact content and any previous target/outcome |
| Next decision | Resolve a material gap, create the requested target, or recover its known outcome |
| Exit | Verified new ALE and continued agreed work, or a plain-language remaining blocker |

Infer routine name, description and instructions from the task. Do not ask for
manifest fields one by one. Keep exact supplied content; do not label an
agent-authored manifest human-reviewed. Use "Creating your ALE" for progress,
not command issuance, observer details or a generated UUID.

For newly drafted checks, use a small agreed CLI evaluation to review actual
outputs and grading before drawing a quality conclusion.

## Choose the source-specific path

Use installed capabilities and [source contracts](../references/cli.md).
Ordinary creation uses the public environment metadata and service-assigned ID.
A requested seeding operation needs its own supported CLI route and source scope.

## Establish the creation contract

Reuse verified setup or resolve its actual gap through [Onboarding](onboarding.md).
Distinguish new creation from initializing/importing into existing state.
Pin the intended account, supported client/transport and target. Copilot
generates machine fields; the person need not supply them.

Creation can affect defaults or active configuration, and has no implied
rollback. Explain material consequences when relevant. A fixed target is not
an idempotency guarantee. Do not create an ALE as a connectivity probe.

## Carry the agreed creation

The requested or agreed creation, with any resources and first trial or
evaluation it includes, carries through normal permissions as
[keep approvals separate](../references/cli.md#approval-and-recovery)
describes. Creation does not silently add unrelated work. Never invent a
development label to make a command pass.

## Current confirmed path

Create through the [CLI contract](../references/cli.md):

```
frontier-tuning -c "<session-config>" -o json environments create --name "<name>" --description "<description>"
```

Before creating, read `environments list` and
compare its names with the new one exactly. The service accepts a duplicate
name, and a second ALE with the same name is easy to confuse with the first
later: if one exists, say so and let the person choose to reuse it, pick
another name or create the duplicate. One page is not the whole directory; say
when it was not exhaustive.

Preserve exact multiline instructions, including `##` headings; do not flatten
headings or shorten the content. `environments create` returns the new ID and records it in the selected
task-local config file.

Use `-c "<session-config>"` for creation. The CLI writes its confirmed
`env_id` to the selected file and reports `configUpdated`.
Save instructions through the skill route after the environment exists.
Consult current CLI support for any requested seeding operation.

A known pre-dispatch refusal or an unknown actual effect follows
[before and after an effect](../references/cli.md#approval-and-recovery).
If the creation might have happened, read the exact target before anything else.

Unsupported seeding, unsafe operations and actual host/service denials remain
binding. Never evade them with scripts, direct HTTP or a different transport.

## Observe a supported creation outcome

1. Retain the service-returned environment ID and read it with
   `environments get "<ale-id>"`. Unknown creation outcomes need directory
   reconciliation before another create.
2. Inspect initialized defaults needed for the next step. Keep empty, unread
   and partial state distinct. Use dedicated resource reads for skills,
   samples, evaluations and models.
3. For a training-setup failure, inspect the available connector evidence and
   ask before a connector change. Report unavailable built-in state explicitly.
4. Show the verified ALE and its observed resources in chat.
5. Continue the requested instructions, checks and agreed first trial or
   evaluation. Routine bookkeeping follows the existing task agreement.

Keep prepared, reported-not-run, reported-sent, observed and unknown distinct
internally. Verify quietly and use ordinary truthful wording. If the target
cannot be verified, explain the remaining issue without claiming success.

**Return:** the verified milestone and next useful action, not a warning recital.
Creation alone does not establish that the business workflow succeeded.
