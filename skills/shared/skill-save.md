# Skill saving

Apply [CLI readiness](cli.md#readiness), [Conversation](conversation.md) and
[work context](work-context.md) before saving accepted content.

## Skill creation and reviewed intake

Creation takes Markdown with single-line name/description metadata, a
`## Prompt` section and checklist criteria beneath rubric headings:

```markdown
---
name: Travel Helper
description: Answer travel-meal reimbursement questions.
generateRubrics: false
---

## Prompt
Apply the supplied policy. Refer exceptions to Finance.

## Rubrics
### Policy accuracy
- Apply the supplied rules and exclusions.
```

Keep a broader playbook as context unless included in the tuning skill's scope.
Preserve supplied sources separately from the accepted candidate.
Within the supported 1.x range, check installed `skills create --help` for
`--file` with `--prompt` and `skills get --help` for `--show-rubrics`.
Missing support is a compatibility blocker.

| Input | Contract |
| --- | --- |
| Name and description | The CLI splits at the first colon and trims values without decoding escapes. Use plain values, not block scalars. Review any folding or adaptation before saving. |
| Supplied rubrics or explicit instruction-only save | Set `generateRubrics: false` and omit `--generate-rubrics`. `skills init-md` otherwise defaults generation to true. Missing criteria follow the shared authoring choice unless instruction-only saving is accepted. |
| Instructions | Send complete accepted text as literal `--prompt` beside `--file`, not a heading regex or picker summary. Preserve supported Unicode, newlines, headings, fences and final guardrails; omit outer Prompt/Rubrics delimiters. |
| Criteria and supported fields | Preserve names, criteria, exceptions, uncertainty and the Cannot-judge and not-applicable distinction. Resolve unsupported fields first. |

File-only ingestion can truncate at a fenced `##` heading or treat examples as
rubrics. The CLI parses `--file` first. Use a nonempty transport Prompt and
complete instructions in `--prompt`.

## Check literal input

Before creating or updating a tuning skill, define this shared preflight in
the current PowerShell process. It checks approved text without changing it
or printing environment values.

```powershell
$AssertLiteralArgument = {
  param([string]$Prompt, [string]$Markdown = "")
  if (($Prompt + $Markdown) -match '[\u00ad\u034f\u200b-\u200f\u202a-\u202e\u2060-\u2069\ufeff]') { throw "The CLI removes invisible Unicode. Review this input before saving." }
  if ($IsWindows) {
    $ExpansionError = "The Windows CLI expands this input. Review it before saving."
    if ($Prompt -match '^~|\$\$|%%') { throw $ExpansionError }
    # File names exclude control characters unless a later ".." removes them; glob brackets stop at separators.
    if ($Prompt -match '[*?[]' -and ($Prompt -replace '\[!?\]?[^\]/\\]*\]', '') -notmatch '[\x00-\x1f](?![\s\S]*[/\\][. ]*\.\.[. ]*(?:[/\\]|$))') { throw $ExpansionError }
    # Look ahead so an earlier percent sign cannot consume a later opening.
    foreach ($reference in [regex]::Matches($Prompt, '(?=\$(?:\{(?<name>[^}]+)\}|(?<name>[a-zA-Z0-9_-]+))|%(?<name>[^%]+)%)')) {
      if ([Environment]::GetEnvironmentVariables().Keys -contains $reference.Groups["name"].Value) { throw $ExpansionError }
    }
  }
}
```

The Windows CLI can expand defined `$NAME`, `${NAME}` and `%NAME%` references
before parsing command options. Literal shell argument passing does not prevent
that. This preflight conservatively rejects those references, including quoted
ones. It checks overlapping openings and rejects doubled `$$` and `%%`, which
the Windows entry point also changes. That entry point also expands a leading
`~` to a home directory and replaces wildcard text that matches files with
their paths. The preflight rejects a leading `~`, and rejects `*`, `?` and `[`
unless a control character outside `[...]`, such as a line break, makes a file
match impossible. A later `..` path segment can remove that character, so it
doesn't count there. Undefined references and other literal shell text remain
allowed.
Leave rejected source unchanged and request a reviewed revision or report the
compatibility blocker. Never substitute environment values into accepted text.
Other platforms still require strict read-back; this check establishes no
cross-platform CLI guarantee.

## Skill creation

Use a UTF-8 prompt source and new agreed `$SkillPath`:

```powershell
if ($PSVersionTable.PSVersion -lt [version]"7.3") { throw "Lossless native arguments require PowerShell 7.3 or newer." }
$PSNativeCommandArgumentPassing = "Standard"
$ApprovedPrompt = Get-Content -LiteralPath $PromptPath -Raw -Encoding utf8
if ([string]::IsNullOrWhiteSpace($ApprovedPrompt)) { throw "The approved prompt is empty." }
foreach ($value in @($ApprovedName, $ApprovedDescription)) {
  if ($value -isnot [string] -or [string]::IsNullOrWhiteSpace($value) -or $value.Contains("`r") -or $value.Contains("`n") -or $value -cne $value.Trim()) { throw "Review single-line metadata before saving." }
}
$SkillMarkdown = "---`nname: $ApprovedName`ndescription: $ApprovedDescription`ngenerateRubrics: false`n---`n`n## Prompt`nInstructions are supplied through the literal --prompt argument.`n"
$SkillPath = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath($SkillPath)
if (Test-Path -LiteralPath $SkillPath) { throw "Choose a new transport file; preserve the existing source." }
& $AssertLiteralArgument $ApprovedPrompt $SkillMarkdown
[System.IO.File]::WriteAllText($SkillPath, $SkillMarkdown, [System.Text.UTF8Encoding]::new($false))
$arguments = @("-o", "json", "-e", $AleId, "skills", "create", "--file", $SkillPath, "--prompt", $ApprovedPrompt)
& frontier-tuning @arguments
if ($LASTEXITCODE -ne 0) { throw "Skill creation failed; reconcile before another write." }
```

Append reviewed rubrics before the preflight, retaining accepted importance
and enabled states. Leave unsupported input unchanged and request a revision.

Keep task-local `-c` and explicit `-e` in every call, preserving configuration
and default environment. On Windows, use the native `.exe`, not a `.cmd` wrapper.
Other shells need lossless argument arrays.

Creation is upsert-by-name. Check exact-ALE collisions, including continuation pages.
Resolve matches as exact-ID updates or choose another name.
Incomplete listings prove no absence; the check does not reserve the name.
Omitted fields differ from empty ones; an explicit empty rubric set clears criteria.

The CLI creates skills and rubrics enabled, with importance `medium` when omitted.
Writes are sequential, not atomic. Never create as a parser probe.

## Verify the complete save

Use `skills get "<SKILL_ID>" --show-rubrics`, adding rubric reads as needed.
Compare the entire saved prompt and description and every rubric name, criterion and supplied supported field.
Lengths, prefixes, counts or receipts are not content verification.

Use retained `$SkillId` and accepted `$ApprovedName`, `$ApprovedDescription`,
`$ApprovedPrompt`, boolean `$ApprovedEnabled` and `$ApprovedRubrics`.
Use `@()` for no checks; otherwise use ordered objects with `rubricName`,
string-array `checklistItems`, lowercase `importance` and boolean `isEnabled`,
in that property order.

`get --show-rubrics` returns `{skill: {...}, rubrics: [...]}`. Validate that
envelope before comparing its content:

```powershell
$arguments = @("-o", "json", "-e", $AleId, "skills", "get", $SkillId, "--show-rubrics")
$Ordinal = [System.StringComparison]::Ordinal
$ReadJson = & frontier-tuning @arguments
if ($LASTEXITCODE -ne 0) { throw "Skill read failed." }
try { $ReadBack = ConvertFrom-Json -InputObject ($ReadJson -join "`n") -AsHashtable -NoEnumerate -ErrorAction Stop }
catch { throw "Malformed skill read-back JSON." }
if ($ReadBack -isnot [System.Collections.IDictionary] -or $ReadBack.skill -isnot [System.Collections.IDictionary] -or $ReadBack.rubrics -isnot [array]) { throw "Malformed skill read-back envelope." }
$SavedSkill = $ReadBack.skill
foreach ($field in @("id", "displayName", "prompt", "description")) {
  if (-not $SavedSkill.Contains($field) -or $SavedSkill[$field] -isnot [string]) { throw "Missing or invalid skill read-back field." }
}
if ($SavedSkill.isEnabled -isnot [bool]) { throw "Missing or invalid skill enabled state." }
if (-not [string]::Equals($SavedSkill.id, $SkillId, $Ordinal)) { throw "Wrong skill identity." }
foreach ($rubric in $ReadBack.rubrics) {
  if ($rubric -isnot [System.Collections.IDictionary] -or $rubric.id -isnot [string] -or [string]::IsNullOrWhiteSpace($rubric.id) -or $rubric.rubricName -isnot [string] -or $rubric.checklistItems -isnot [array] -or $rubric.importance -isnot [string] -or $rubric.isEnabled -isnot [bool]) { throw "Malformed rubric read-back." }
  foreach ($item in $rubric.checklistItems) {
    if ($item -isnot [string]) { throw "Malformed rubric checklist." }
  }
}
$SavedPrompt = $SavedSkill.prompt
$SavedDescription = $SavedSkill.description
if (-not [string]::Equals($SavedSkill.displayName, $ApprovedName, $Ordinal)) { throw "Saved name differs from approved content." }
if ($SavedSkill.isEnabled -cne $ApprovedEnabled) { throw "Saved enabled state differs from the approved state." }
if (-not [string]::Equals($SavedPrompt, $ApprovedPrompt, $Ordinal)) { throw "Saved prompt differs from approved content." }
if (-not [string]::Equals($SavedDescription, $ApprovedDescription, $Ordinal)) { throw "Saved description differs from approved content." }
if ($ReadBack.rubrics.Count -ne @($ApprovedRubrics).Count) { throw "Saved rubrics differ from approved content." }
$Unmatched = [System.Collections.Generic.List[string]]::new()
foreach ($rubric in $ReadBack.rubrics) {
  $content = [ordered]@{ rubricName = $rubric.rubricName; checklistItems = @($rubric.checklistItems); importance = $rubric.importance; isEnabled = $rubric.isEnabled }
  $Unmatched.Add((ConvertTo-Json -InputObject $content -Depth 100 -Compress))
}
foreach ($approved in $ApprovedRubrics) {
  $expected = ConvertTo-Json -InputObject $approved -Depth 100 -Compress
  $index = $Unmatched.IndexOf($expected)
  if ($index -lt 0) { throw "Saved rubrics differ from approved content." }
  $Unmatched.RemoveAt($index)
}
```

Check exact ALE/skill associations, identities, enabled states,
importance and unrelated resources separately. Retain rubric IDs.
Verify membership by exact-ALE listing or target read and compare unrelated
state with its pre-write snapshot.
Missing, paged, failed or truncated read-back leaves the save unverified.
Reconcile before another write. A wrong JSON path or stale local variable needs
another read and corrected check, not creation. Never normalize a mismatch to pass.
Stop after a requested intake save rather than starting generation, evaluation or publication.

## Instruction edits

Keep the original. Load the approved candidate into `$ApprovedPrompt`, define
the [same preflight](#check-literal-input), then validate and pass it literally:

```powershell
if ($PSVersionTable.PSVersion -lt [version]"7.3") { throw "Lossless native arguments require PowerShell 7.3 or newer." }
$PSNativeCommandArgumentPassing = "Standard"
& $AssertLiteralArgument $ApprovedPrompt
$arguments = @("-o", "json", "-e", $AleId, "skills", "update", $SkillId, "--prompt", $ApprovedPrompt)
& frontier-tuning @arguments
```

Include the selected `-c` prefix and verify the saved prompt and preserved
rubrics and knowledge. Update's `--file` is JSON; creation's is Markdown.
