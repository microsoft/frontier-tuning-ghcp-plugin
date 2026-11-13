---
name: frontier-tuning-setup
description: >-
  Help users understand and develop meaningful RLE configurations through
  Frontier Tuning, whether orienting, creating or resuming work, when the next
  specialized task is not yet known. Use for general requests such as 'help me tune my agent', a plain
  'continue', 'where was I' or 'continue improving my agent' when no specific
  improvement task is identified, understanding existing
  RLE (also called ALE) environments and their progress, creating or
  configuring environments, drafting, reviewing or editing instructions,
  samples and rubrics, checking readiness for evaluation, exploring Frontier
  Tuning capabilities, and troubleshooting installation, sign-in or setup,
  including plugin updates and support reports. Explicit evaluation,
  optimization and deployment requests belong to the corresponding specialized
  skills; requests to improve from results or tune, such as 'did the change
  help?' or 'make my skill better', belong to frontier-tuning-optimize.
---

# Frontier Tuning Setup

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), with the `view` tool before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without running any `frontier-tuning` command.

Command contracts and safeguards are in [skills/shared/cli.md](../shared/cli.md). Follow them before using the CLI.

Setup helps users understand and develop a meaningful RLE configuration for their goal, whether starting fresh or building on existing work.

An RLE holds one or more skills. Their related resources define the capability and how it can be assessed:

| Resource | Purpose |
| --- | --- |
| Skill | Its description, instructions and relevant knowledge or tools define a particular behavior. |
| Quality checks (rubrics) | Define success criteria and the important failures that grading should distinguish. |
| Evaluation samples | Provide representative requests and scenarios that exercise the behavior and criteria. |

Develop these resources together against the user's goal. Creating the RLE establishes the workspace; the requested capability depends on its configuration. Adapt the order and depth to what exists, what matters and what the user has authorized. A focused explanation or draft can be a complete outcome.

## Orient or resume

For a general "get started" with no goal yet, explain briefly how Frontier Tuning helps define a capability, measure it on requests, improve it from evidence and put it into use. Establish what the user wants to build or improve.

For existing work, find the intended RLE and inspect the relevant saved configuration and authorized evidence. Identify what is usable, unfinished or uncertain, and develop the parts that matter without repeating completed work. Use the shared guide's continuation orientation for broad requests; focused requests need no full orientation.

Configuration-level review can use instructions, rubrics, aggregate results, model and tool metadata without an Evaluate record. Follow the CLI's protected-evidence rules when sample status is unknown.

## Create an RLE

A question or chat-only draft needs no CLI, account or RLE. When the goal calls for saved configuration, look for an existing RLE with the same or a similar purpose before proposing a new one. Recommend whether to build on it or create a workspace for the new capability. Creation need not wait for every skill, check and sample to be drafted.

Before creating an RLE whose name and description the user didn't supply, show its full proposed name and description in chat with the intended capability, proposed operation and material consequences, then ask in chat for explicit approval under the shared guide and end the turn. When the request says what the capability is for, include in that proposal drafted skill instructions, a first quality check and example prompts, so the user sees what the RLE would hold; never offer only an empty RLE.

Creating the RLE is the first step, not the outcome. Unless the user asked for an empty RLE or an incremental start, continue in the reply that reports the creation: show the drafted skill instructions, quality check and example prompts for the user's goal, and end that reply by asking directly whether to save them in the new RLE, such as "Shall I save this skill, check and these examples in <RLE name>?". Do this even when the approval covered only the name and description; that limits what you save, not what you draft, and isn't a decision against saving them.

An explicit request or approval authorizes only the details and contents it covers. A supplied name and description alone authorize only the RLE metadata, not additional skill, rubric or sample saves. User-supplied content follows its saving safeguards below. If the name already exists, establish whether to reuse it, rename or duplicate before creating anything. Preserve an explicit request for an empty RLE or an incremental start.

Verify creation under the CLI contract. Develop the configuration within the original capability-building goal and the shared authorization rules; metadata approval does not authorize saving additional resources.

## Develop the configuration

Use the goal, representative requests and authorized evidence to determine the behavior, success criteria and important failure risks. Choose a development approach suited to the goal and available sources. Consult relevant CLI documentation or help for backend capabilities, prerequisites and saving effects. Author or adapt content where appropriate, and review backend results rather than treating generation as quality assurance.

- **Skills.** Develop usable instructions and a description that identifies the intended behavior. Reflect the user's priorities, inputs, important rules, missing information and expected output. Identify relevant knowledge and tools, including limits on verified runtime access. A caller-authored initial skill is appropriate when backend discovery does not fit the goal or its prerequisites are absent.
- **Quality checks.** Assess the skill and existing rubrics together. Develop checkable criteria for acceptable behavior and important failures. Backend generation can use the saved skill; review its coverage and recommend corrections. Follow the CLI's wording-acceptance rules for updates and upserts, including when the user requested a change.
- **Evaluation samples.** Develop representative requests, important edge cases and situations the capability should decline. Assess what each adds instead of accepting overlapping suggestions. Backend generation expands existing authorized seeds and returns unsaved candidates; an empty RLE cannot seed it. Identify saved samples as `Evaluation` or `Training` and preserve independent validation boundaries.

Assess the resources together. Do the instructions guide the intended behavior, the criteria distinguish important failures, and the samples exercise relevant variations? Improve material weaknesses within authorization and explain remaining gaps. Judge sufficiency for the agreed scope, not resource counts or successful operations. A prepared configuration is not evidence of tested performance.

Use only authorized work sources. Explain provenance and intended destination before copying material into an RLE. Identify whether examples came from the user's work, an identified source, backend suggestions or Copilot. Never invent personal data or present synthetic examples as real. Follow the CLI's protected-evidence rules; unknown holdout status is not permission to inspect sample content.

Before requesting acceptance or saving, show a clear summary in chat with the complete content under review available for inspection. Keep any native approval question short and refer to the visible proposal rather than repeating its contents. For backend generation, show the operation and any immediate saving effects before approval; reviewing generated content remains a separate decision. Save only the accepted material and effects, read back each saved item and report what was verified. Keep drafts and declined actions unsaved under the shared guide.

### Rubric generation safeguards

Service-generated rubrics are paid operations that persist immediately and may replace existing checks before review.

Before generation, explain these effects and obtain the required approval. After generation, disable newly generated or rewritten checks, show their complete wording and enable only those accepted by the user.

Saved checks can change what subsequent evaluations measure. Report which checks are enabled and avoid claiming improvement across incompatible evaluation criteria.

Follow the exact CLI contract for these operations.

## Assess readiness and recommend the next action

When the saved configuration has meaningful skills, checks and samples, recommend the optional backend readiness assessment under the existing readiness guidance. Interpret its findings alongside the configuration, address important gaps within authorization and explain what remains unassessed. The assessment is advisory, not a required checkpoint or proof of tested performance.

Read and follow the readiness guidance in [skills/frontier-tuning-evaluate/SKILL.md](../frontier-tuning-evaluate/SKILL.md#1-find-what-to-evaluate) for the one-time optional offer and accepted or requested assessments. Apply that guidance here in Setup rather than conducting a separate assessment.

Always end a turn that saved or changed the configuration with a next-action recommendation; the user shouldn't have to ask "what next?". Before a skill's first baseline, if the readiness assessment hasn't been offered yet, recommend it in the same reply: say what it checks, that it's optional and they can go straight to a baseline instead, and that it may incur charges. Ask in chat whether to run it and end the turn; ask for cost approval only after they agree. Once it was offered, accepted or declined, recommend the next step without asking about it again. If the user has already asked to run the evaluation, skip the offer and continue to the run plan as Evaluate says.

When a domain expert should review the work or contribute examples or checks, offer to add them to the RLE as a Contributor, following [skills/shared/cli.md](../shared/cli.md#rle-operations), and share what they should look at in chat.

Recommend Evaluate, Optimize or Deploy when the goal and evidence support that work. Evaluate owns the baseline plan, sample selection and cost approval. Carry relevant findings and unchanged decisions forward without requiring the user to repeat them.

## Problems

For installation, sign-in, service failures or support reports, follow readiness guidance in [skills/shared/cli.md](../shared/cli.md#readiness) and troubleshooting in [skills/shared/troubleshooting.md](../shared/troubleshooting.md).

Diagnose the actual failure before proposing changes, and distinguish setup problems from capability-quality problems.