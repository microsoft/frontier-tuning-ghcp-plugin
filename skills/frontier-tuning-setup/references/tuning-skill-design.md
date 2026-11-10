# Tuning-skill design

Define the task the tuning skill will perform. For tuning-skill structure and
resource relationships, read the [domain model](../../shared/domain-model.md).
Use the task's accepted policy and material.

| Part | Useful content |
| --- | --- |
| Inputs | What information the agent receives or retrieves and what may be missing |
| Actions | The work to perform and how to use the available evidence |
| Outcome | What a useful response or result contains |
| Limits and exceptions | Actions requiring human judgment, unsupported cases and how to handle uncertainty |

Put every required agent behavior in the instructions. Distinct capabilities may need
separate tuning skills. Keep ordinary variations of one task in the same
tuning skill.
For a drafted description or instructions, follow
[proposal review](../../shared/conversation.md#review-a-proposal).

## Service instruction candidates

When drafting, follow Setup's [drafting guidance](../SKILL.md#draft-material)
and the [service discovery bindings](service-authoring.md).

Before asking which service candidate to explore, use
[proposal review](../../shared/conversation.md#review-a-proposal) for the comparison.
For each candidate, show its purpose and distinguishing behavior from the returned
`description`, `prompt` and any `steps`. Keep the comparison compact with useful
excerpts of `prompt`; expand the full returned instructions in chat when needed
for review. Explain your recommendation using those differences.

Help the user choose which suggestions to use or save. Make clear that these
suggestions are unsaved. Distinguish your summary or interpretation and any
proposed adaptation from returned content. Show relevant
source summaries as provenance, not verified bindings or access. Empty or missing
tools do not establish retrieval support. State missing instruction content as a
gap instead of inventing it.

Disclose that the CLI omits exact suggested knowledge bindings. Offer a
content-only adaptation with sources agreed separately; the user must accept
that limit before saving. Resolve source identities before configuring
grounding, retaining unresolved references as open decisions.
Preserve unrelated instructions and sources. Save the reviewed snapshot.

Use reviewed intake for accepted instructions and environment configuration
for agreed sources. Describe edited content as an adapted suggestion.
For claims about the saved result, follow
[observed outcomes](../../shared/evidence.md#outcomes).

[Environment operations](../../shared/environment-operations.md#configure-an-ale)
owns tool and source configuration.
[Resource authoring](../../shared/environment-operations.md#save-resources)
owns input placement and formats.
[Reviewed intake](../../shared/skill-save.md#skill-creation-and-reviewed-intake)
owns preservation and complete saved-content verification.
