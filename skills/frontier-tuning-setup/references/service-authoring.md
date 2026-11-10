# Service authoring CLI bindings

Use these capabilities to suggest initial tuning-skill instructions or example
prompts. Follow Setup's [drafting guidance](../SKILL.md#draft-material) for
authoring choices and the [CLI contract](../../shared/cli.md) for invocation
and readiness.

## Skill suggestions

`skills suggest` looks at signed-in Microsoft 365 activity beyond ALE
registration. It takes no task input and returns no exact source bindings.

## Sample suggestions

`samples suggest` requests example prompts for one tuning skill. Its documented
input is the skill ID. The response does not identify the source material used
to produce the prompts; `isPublicSuggestion` does not verify their provenance.
Do not assume it uses the same Microsoft 365 activity as skill suggestions or
can filter to specific sources.

Disclose unknown source access when agreeing this operation.
If that uncertainty prevents agreement, return to
Setup's [drafting guidance](../SKILL.md#draft-material).

## Command bindings

`rubrics generate` saves or realigns criteria, retaining IDs.
Auto-acceptance can fail; verify saved criteria.

| Command | Output and effects |
| --- | --- |
| `skills suggest` | `{skillSuggestions: [{name, description, shortDescription, prompt, steps, tools, knowledgeSources: [{name, type}]}], status}`. `Refreshing` has usable cached candidates. |
| `samples suggest --skill-id "<SKILL_ID>"` | `{samples: [{id, displayName, prompt, skillId, label}], isPublicSuggestion: true}`. Replaces cached suggestions for that skill. |
| `samples update "<SUGGESTION_ID>" --file "<APPROVED_JSON>"` | Fields: `displayName`, `prompt`, `skillId`, `label`. Roles: Evaluation = `Evaluation`, Training = `Finetuning`. Read back with `samples get "<SUGGESTION_ID>"`. |

Suggestions poll internally. In JSON or noninteractive mode,
`--create` saves every candidate.
