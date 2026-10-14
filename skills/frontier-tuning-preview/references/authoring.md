# Preserve instructions, checks and sample meaning

## Skill creation

`skills create --file` accepts Markdown with name/description frontmatter,
`## Prompt` for instructions, and checklist bullets beneath rubric headings:

```markdown
---
name: Travel Helper
description: Answer travel-meal reimbursement questions.
---

## Prompt
Apply the supplied travel policy. Explain the relevant rule concisely.
Refer exception requests to Finance.

## Rubrics
### Policy accuracy
- Apply the supplied rules and relevant exclusions correctly.
### Clear explanation
- Explain the decision and its policy basis.
```

The short description is routing/picker text. The prompt holds the procedure.
Keep rubric text in checklist bullets. Read back the full prompt, checks and
enabled states after saving.

Creation is upsert-by-name. Read existing resources first when resuming and use
the exact skill ID for updates. An explicit empty rubric set clears criteria;
preserve omitted versus empty fields.

## Instruction edits

Capture the original, review the candidate, and send the full approved prompt
as one argument:

```powershell
$ApprovedPrompt = Get-Content -LiteralPath $PromptPath -Raw -Encoding utf8
$arguments = @("-o", "json", "-e", $AleId, "skills", "update", $SkillId, "--prompt", $ApprovedPrompt)
& frontier-tuning @arguments
```

Add the selected task-local `-c` prefix when that workflow uses one.
Read back the saved prompt and preserved rubrics/knowledge.
The update command's `--file` input is JSON; skill creation's `--file` is Markdown.

## Samples

Keep reusable procedure in the tuning skill, case facts in the request or
authorized source, and judgments in the quality checks.

```text
samples create --skill-id "<SKILL_ID>" --type Evaluation --prompt "<NATURAL_REQUEST>"
```

Each sample belongs to one skill. Use explicit Training labels for approved
refinement or model-training examples. Keep final validation cases separate.
For bulk upload, a JSONL row can be `{"Prompt":"<natural request>"}`; the command
supplies the owning skill and explicit type.

Save meaningful requests that exercise the intended input/tool path. A case
with supplied facts measures reasoning over those facts; live retrieval
requires the intended source and tool path.

## Knowledge and provided expertise

Read only the source scope the person supplies or authorizes. Distinguish source
research from the ALE's runtime access. Review an uploaded skill/check pair
in chat and preserve its exact accepted content and destination.

For requested persistent skill grounding, current CLI skill knowledge accepts
supported file/folder references, including file-URL shorthand via `--knowledge`.
Resolve source identity through the CLI and read back the stored references.
Replacement of a knowledge list needs the complete intended list.
