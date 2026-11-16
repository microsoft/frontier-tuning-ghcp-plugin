---
name: frontier-tuning-setup
description: >-
  Develop tuning environment configurations through Frontier Tuning when the next specialized
  task is not yet known. Use for requests to build an agent from a supplied skill,
  'help me tune my agent', a plain
  'continue', 'where was I' or 'continue improving my agent' when no specific
  improvement task is identified, inspecting existing tuning environments (also called RLEs or ALEs),
  creating or
  configuring environments, drafting, reviewing or editing instructions,
  samples and evaluation criteria (rubrics), checking readiness for evaluation, exploring Frontier
  Tuning capabilities, including gathering expert input to build or improve a
  capability, and troubleshooting installation, sign-in or setup,
  including plugin updates and support reports. Evaluation, optimization and
  deployment belong to their specialized skills. Standalone custom-agent
  profiles alone are outside this skill; requests to improve from results or tune, such as 'did the change
  help?' or 'make my skill better', belong to frontier-tuning-optimize.
---

# Frontier Tuning Setup

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), with the `view` tool before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without running any `frontier-tuning` command.

Command contracts and safeguards are in [skills/shared/cli.md](../shared/cli.md). Follow them before using the CLI.

Setup helps users understand and develop a meaningful tuning environment configuration for their goal, whether starting fresh or building on existing work.

A tuning environment holds one or more skills. Their related resources define the capability and how it can be assessed:

| Resource | Purpose |
| --- | --- |
| Skill | Its description, instructions and relevant knowledge or tools define a particular behavior. |
| Evaluation criteria (`rubrics` in the CLI) | Define success criteria and the important failures that grading should distinguish. |
| Evaluation samples | Provide representative requests and scenarios that exercise the behavior and criteria. |

Develop these resources with the user against their goal. Creating the tuning environment is only the start; the requested capability depends on its configuration. Adapt the order and depth to what exists, what matters and what the user has authorized. An explanation or unsaved draft is a complete outcome when that is the user's requested scope, rather than an intermediate proposal in capability development.

## Orient or resume

For a general "get started" with no goal yet, explain briefly how Frontier Tuning helps define a capability, measure it on requests, improve it from evidence and put it into use. Establish what the user wants to build or improve.

Interpret agent-building requests from the intended outcome and Frontier Tuning context, not the supplied skill's name or file format. In Setup, recommend early tuning environment establishment with the supplied skill as the starting point unless the user clearly wants a standalone custom-agent profile or another outcome. Clarify only material ambiguity. A decision to keep a proposal as a draft limits its saving or use; it does not change the broader goal. Continue useful unsaved preparation within that scope.

Use the goal and relevant existing work to establish a useful starting point. Obtain and inspect content from available attachments, available skills, authorized sources or saved resources. Ask for inaccessible material when it matters to the next decision. Reuse content and decisions already available rather than repeating questions or unchanged reads. Judge suitability from the content, not its name or existence.

Invite contributions that could shape the capability or resolve a material gap in the inspected work. Before developing new skill instructions when useful starting material is still missing, invite the user to paste, upload or reuse existing instructions and let them respond. Explain what their material would add, with a recommended default if they have nothing or prefer to start fresh. Apply the same judgment to evaluation criteria, representative documents and examples with expected outcomes. This is collaboration around the goal, not an opening choice of instruction source; clarify when the user's knowledge or preference is needed under the shared guide.

For existing work, discover relevant tuning environments through the CLI directory using the user's goal or supplied names, rather than requiring their IDs. Assess how the intended tuning environment's configuration and the user's material fit the goal. Explain what to preserve, improve, bring into the tuning environment or create, with reasons grounded in the inspected work and remaining gaps. Preserve useful material rather than replacing it with generic generated content. Use the shared guide's continuation orientation for broad requests; focused requests need no full orientation.

Configuration-level review can use instructions, evaluation criteria, aggregate results, model and tool metadata without an Evaluate record. Follow the CLI's protected-evidence rules when sample status is unknown.

## Create a tuning environment

A question or chat-only draft needs no CLI, account or tuning environment. When the goal calls for saved configuration, discover relevant tuning environments and judge capability fit, inspecting their saved configuration when needed. Similar names or descriptions alone do not justify reuse. Recommend reuse only with meaningful evidence of fit; otherwise recommend creating a new tuning environment and request its approval as below, without making a choice among loosely related candidates a prerequisite. Creation need not wait for every skill, criterion and sample to be drafted.

Before creating a tuning environment whose name and description the user didn't supply, show its full proposed name and description in chat with the intended capability, proposed operation and material consequences, then request one explicit approval under the shared guide's presentation and host rules. Propose establishing the tuning environment early for Frontier Tuning development, without holding useful unsaved preparation behind creation. Use reasonable stated defaults for routine details; clarify missing intent only when it materially affects the proposal.

A request to create a tuning environment for a goal does not approve metadata Copilot has yet to propose. Include how the tuning environment will support skill development and backend criteria or examples in the recommendation, while keeping their content and saves separately reviewable.

Creating the tuning environment is not completion of the capability-building goal. Continue useful development from inspected work and identify what remains, within the user's scope and approval.

An explicit request or approval authorizes only the details and contents it covers. A supplied name and description alone authorize only the tuning environment metadata, not additional skill, evaluation criterion or sample saves. User-supplied content follows its saving safeguards below. If the name already exists, establish whether to reuse it, rename or duplicate before creating anything. Respect an explicit empty-tuning environment, draft-only or incremental request.

Verify creation under the CLI contract. Develop the configuration within the original capability-building goal and the shared authorization rules; metadata approval does not authorize saving additional resources.

## Develop the configuration

Use the goal, inspected material and representative requests to determine the behavior, success criteria and important failure risks. Prefer Frontier Tuning's backend generation for new criteria and examples when its capabilities and authorized sources fit the goal. Copilot can prepare inputs or seeds and refine results; explain and recommend an alternative when the backend is unsuitable, unavailable or not approved, rather than silently substituting Copilot-generated content. Consult relevant CLI documentation or help for prerequisites and saving effects, and review backend results rather than treating generation as quality assurance.

Use [service generation, skills/shared/cli.md](../shared/cli.md#service-generation) to distinguish goal-led drafting from discovery based on Microsoft 365 activity. Skill suggestions cannot take the user's task description; explain why Copilot drafts or adapts instructions for a stated goal. Sample suggestions can supply initial examples, while sample generation expands existing seeds. Choose from their actual prerequisites and authorized sources rather than treating them as interchangeable.

- **Skills.** Develop usable instructions and a description that identifies the intended behavior. Build on useful user instructions, reflecting their priorities, inputs, important rules, missing information and expected output. Identify relevant knowledge and tools, including limits on verified runtime access. Copilot can draft an initial skill; backend enrichment can refine saved instructions where useful. Review proposed refinements against the user's material before applying them, using a preview when supported.
- **Evaluation criteria.** Assess the skill and existing evaluation criteria together. Preserve suitable criteria and address contradictions or missing criteria for acceptable behavior and important failures. Prefer a distinct quality dimension or important failure per criterion; propose splitting compound criteria when that improves grading. Backend generation uses the saved skill and can rewrite existing criteria; prefer targeted corrections when useful criteria already exist, and review generated coverage. Follow the CLI's wording-acceptance rules for updates and upserts, including when the user requested a change.
- **Evaluation samples.** Preserve relevant user examples and identify missing variations, important edge cases and situations the capability should decline. Use supported backend suggestions for those gaps where appropriate; inspect their source limits and assess what each adds instead of accepting overlapping suggestions. Review candidates before saving. Identify saved samples as `Evaluation` or `Training` and preserve independent validation boundaries.

Assess alignment across skills, criteria, examples, execution model, tools and knowledge where relevant. Do the instructions guide the intended behavior, the criteria distinguish important failures, the samples exercise relevant variations and the execution dependencies support the task? Distinguish configured resources from verified runtime access and unassessed requirements.

Missing repository tools or execution environments may block implementation or a representative execution test, while still allowing skill adaptation, criteria development and evaluation seeds. Preserve the intended behavior and identify what a proposed test can actually assess. Explain unresolved runtime requirements rather than substituting a different capability or claiming execution was verified.

Improve material weaknesses within authorization and explain remaining gaps. Judge sufficiency for the agreed scope, not resource counts or successful operations. A prepared configuration is not evidence of tested performance.

Use only authorized work sources. Explain provenance and intended destination before copying material into a tuning environment. Identify whether examples came from the user's work, an identified source, backend suggestions or Copilot. Never invent personal data or present synthetic examples as real. Follow the CLI's protected-evidence rules; unknown holdout status is not permission to inspect sample content.

For capability-development goals, make the resulting skill proposal actionable once its starting point is established. Recommend saving a suitable draft built from the inspected material or chosen default, or addressing material gaps before saving. Explain what was preserved or changed and why, and obtain approval for the recommended consequential action under the shared guide. Let users revise or redirect the proposal. A draft or a list of remaining work alone does not finish capability development.

Before requesting acceptance or saving, show a concise recommendation in chat and make complete content accessible as readable prose, Markdown or a document, rather than a raw serialized block. Keep any native approval question short and refer to the visible proposal rather than repeating its contents. For backend generation, show the operation and any immediate saving effects before approval; reviewing generated content remains a separate decision. Save only the accepted material and effects, read back each saved item and report what was verified. Keep drafts and declined actions unsaved under the shared guide.

After an approved skill save, continue toward the criteria and examples the capability still needs, applying the backend preference above and the same approval boundaries.

### Criteria generation safeguards

Service-generated evaluation criteria persist immediately and may replace existing criteria before review.

Include immediate saving, replacement and keeping generated criteria disabled until accepted in one normal action approval under [generation approval, skills/shared/cli.md](../shared/cli.md#generation-approval). Approval covers running the disclosed operation, not acceptance of its output.

After generation, disable newly generated or rewritten criteria and review them against the saved skill and user's goal. Explain which criteria distinguish important failures, where wording or coverage is weak and what to preserve or improve. Show their complete wording and enable only those accepted by the user.

Disabling keeps a criterion in the tuning environment. Propose deleting a rejected criterion only with the user's approval, and keep criteria they want for later disabled. Subsequent runs follow [unreviewed criteria, skills/shared/cli.md](../shared/cli.md#unreviewed-criteria).

Saved criteria can change what subsequent evaluations measure. Report which criteria are enabled and avoid claiming improvement across incompatible evaluation criteria.

Follow the exact CLI contract for these operations.

## Assess readiness and recommend the next action

Before recommending readiness for a prepared tuning environment, show a concise review of its actual saved configuration, preferably a table covering skills and counts; evaluation criteria, counts and enabled states; evaluation samples, counts and purposes; selected model; configured tools and verified access; knowledge or dependencies; and material quality gaps. Reuse current verified reads and state incomplete coverage or unknown fields explicitly. Distinguish drafts from saved resources, model proposals from verified selections, and tool configuration from verified runtime access.

Explain what the configuration supports, what remains uncertain and what you recommend improving. Give the user a natural opportunity to review or change it without making configuration acceptance a new approval gate. Saving assets alone does not establish completion; recommend useful corrections to known gaps rather than postponing judgment to an assessment.

Read and follow the readiness guidance in [skills/frontier-tuning-evaluate/SKILL.md](../frontier-tuning-evaluate/SKILL.md#1-find-what-to-evaluate) before the first-baseline handoff and when offering or handling an assessment. Apply that guidance here in Setup rather than duplicating its policy or backend checks.

When a domain expert should review the work or contribute examples or criteria, propose the appropriate invitation or environment access under [skills/shared/cli.md](../shared/cli.md#tuning-environment-operations), and share what they should look at in chat.

Recommend Evaluate, Optimize or Deploy when the goal and evidence support that work. Evaluate owns the baseline plan, sample selection and cost approval. Carry the configuration review, readiness findings or decline, and unchanged decisions forward without requiring the user to repeat them.

## Problems

For installation, sign-in, service failures or support reports, follow readiness guidance in [skills/shared/cli.md](../shared/cli.md#readiness) and troubleshooting in [skills/shared/troubleshooting.md](../shared/troubleshooting.md).

Diagnose the actual failure before proposing changes, and distinguish setup problems from capability-quality problems.