# Samples and initial rubrics

Prepare samples and initial rubrics for the agreed task. For resource meanings,
associations and sample roles, read the [domain model](../../shared/domain-model.md).

## Representative samples

Start with the agreed task, the user's supplied or saved examples and any known
preference for preparing samples. When more examples are needed, follow Setup's
[drafting guidance](../SKILL.md#draft-material) to choose how to fill the gap.
Before requesting service-suggested prompts, read
[sample suggestions](service-authoring.md#sample-suggestions) for required inputs,
effects and source-scope limits.
Include ordinary cases and important exceptions alongside current failures.

For prompts using supplied facts, retrieval or substituted sources, follow
[faithful inputs](../../shared/work-context.md#keep-the-input-faithful).

Keep expected outcomes separate from the sample prompt. They should follow from
the task and available inputs. Let useful variations, ambiguity, missing
information and consequential limits determine sample coverage.
For a proposed expected outcome, follow
[proposal review](../../shared/conversation.md#review-a-proposal).

Sample formats, agreed roles and exposure, bulk upload and verification belong to
[environment operations](../../shared/environment-operations.md#samples-and-knowledge).
Show the actual suggested prompts and retain the reviewed snapshot and selected
IDs. Agree each selected sample's Evaluation or Training role and persistence
before [saving the selection](../../shared/environment-operations.md#samples-and-knowledge).
For unavailable suggestions or uncertain writes, follow
[recovery](../../shared/evidence.md#recover).

## Initial rubrics

Drafts about existing resources follow
[focused work](../SKILL.md#finish-focused-work).

Preserve supplied and already-saved rubrics. Add a supplied or approved check
to an already-saved skill through
[rubric edits](../../shared/environment-operations.md#rubric-edits).
When requested initial generation needs a new skill saved first, use the
[reviewed-intake suppression setting](../../shared/skill-save.md#skill-creation-and-reviewed-intake)
to defer generation to the operation below.
Follow Setup's [drafting guidance](../SKILL.md#draft-material).
For requested or agreed server-side generation
from an empty rubric set, read the saved instructions and
the complete saved rubric set before proposing the operation. Use the
[generation and read-back bindings](../../shared/cli.md#common-operations).

Agree on generation and saving, explaining that criteria are saved before
content acceptance.

Generate only when a successful, complete read confirms an empty rubric set,
both before proposing it and again after generation and write agreement, immediately before
generating. Preserve any criteria that appeared while approval was pending. An
incomplete read leaves generation pending; explain the unresolved state.

Verify the complete active set against generated IDs and criteria, retaining the
pre-generation snapshot for [recovery](../../shared/evidence.md#recover).
Missing, inactive or mismatched criteria leave acceptance unresolved.
Generated rubrics stay saved and pending acceptance when review pauses.
