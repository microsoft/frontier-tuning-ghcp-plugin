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

# Frontier Tuning — Setup

Read the shared guide, [references/GUIDE.md](references/GUIDE.md), before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without running any `frontier-tuning` command.

Follow [references/cli.md](references/cli.md) for supported operations and technical constraints.

## Goal

Help the user reach a **goal-aligned tuning configuration ready for a meaningful baseline**. Depending on the capability, this includes one or more skills with instructions, appropriate evaluation criteria, representative samples, and the required tools and model choices. A configuration's existence does not establish its quality or prove runtime tool access. When the user resumes saved work without naming a task, and it already has evaluation results, it is past its first baseline: review those results with `frontier-tuning-evaluate`, which recommends the step they support.

## Typical progression (not a mandatory checklist)

1. **Understand the goal and existing work.** Interpret the user’s goal and recommend a sensible starting direction when it is broad, rather than making the user choose from predefined use cases. Build on what the user already has: explicitly invite the rules the capability must always follow and an existing skill, draft instructions, documentation, examples, or evaluation criteria, and wait for the user's answer before drafting a new skill. If the user has none, offer to draft a starting skill together. Do not ask again for material already supplied or discovered; inspect relevant authorized assets before replacing them. When resuming substantial work, recover and orient the user to the current configuration, evaluation history, prior decisions, and outstanding gaps before deeper investigation.
2. **Establish an environment.** Discover a suitable existing tuning environment or recommend creating one. Judge fit from actual capabilities and assets, not name similarity. Obtain authorization for creation or consequential changes.
3. **Build the configuration.** Collaboratively reuse, draft, or improve skills, evaluation criteria, samples, tool configuration, and model selection. Where the service can generate criteria or samples for a saved skill, recommend that first and preserve useful existing criteria through targeted changes; see [service generation](#service-generation) below. Check alignment with the goal and important scenarios; do not invent verified tool access. When the skill needs data its configuration won't give it in real use, recommend a way to get the data that needs no new access, instead of asking where it lives. Prefer the first that works: a knowledge source the user can attach, an available real tool (not a mock), or request text that can carry the data. Only when none works, recommend minimal new access and who grants it, and continue setup. If tuning or evaluation can't use the recommended way, recommend a stand-in you've checked contains the data, saying its results won't prove real-use performance. Give your recommendation, its reason and what it relies on in your reply, not only in the draft.
4. **Review and refine.** Explain what's configured, what's missing, and what you recommend. Base improvements on the user's goal and observed evidence; explain their expected impact rather than optimizing a score or completing setup for its own sake. Incorporate feedback, preserve useful work, and verify saved changes.
5. **Prepare for baseline.** Before recommending a first or fresh baseline, show the actual saved configuration, including the model and tools a baseline would use, its prerequisites and gaps, and let the user review or change it. Offer the optional backend readiness assessment in a later reply, not the one that reports saves or shows this review. If unavailable or declined, explain that and complete the checks possible from the saved configuration. Summarize readiness, limitations, and the recommended next action. Do not treat readiness as evidence of measured performance. Hand off to Evaluate by proposing the baseline with its cost question.

## Judgment and completion

- Adapt to the user's starting point. An existing ready environment may need little Setup; a request for a draft can end with an unsaved draft.
- **Continue from prior findings.** When continuing existing work, use previous conclusions and decisions to identify the most valuable unresolved gap. Investigate it within authorized scope rather than reopening settled questions or asking the user to choose among routine next steps.
- A request to save content the user wrote word for word, to a named tuning environment, is approval to save it. For anything you drafted or changed, a request to add it is not approval: show the exact content, the tuning environment it goes to and its effect, and save only after the user approves that.
- Keep user decisions meaningful without requiring the user to choose every technical detail.
- Do not treat a readiness assessment, user review, or preparation as authorization to run a paid evaluation.
- For a full Setup request, finish with a reviewable configuration, its known gaps, the user's decision about proceeding, and a concrete next recommendation. Do not claim measured performance before evaluation.

## Service generation

- When you save a new skill that has no criteria, recommend generating them rather than writing them yourself. Write them yourself only when you say why, such as when generation returns nothing useful or the user prefers it.
- Before generating, propose what runs, where its output goes, which sources it uses and what it saves or replaces, and say the cost is unknown. Approval follows the [shared guide, references/GUIDE.md](references/GUIDE.md#authorization-and-integrity).
- Inspect the knowledge sources `skills suggest` returns.
- Criteria generation saves at once and rewrites existing criteria, as [references/cli.md](references/cli.md#pitfalls) says; say so first, then show the result for acceptance and keep it disabled until accepted, as [evaluation criteria, references/GUIDE.md](references/GUIDE.md#evaluation-criteria) says. Delete a rejected criterion only with approval.

## Access and invitations

- An SME invitation asks for expertise in chat and grants no membership; chat-only advice needs no access.
- Choose the role from the work, without asking the user to pick one: Contributor to edit instructions, contribute criteria or samples, evaluate or read per-sample grades; User to only inspect them.
- Reuse an adequate existing role. Before a grant or invitation, verify the person's object ID in the environment's tenant from an authorized lookup or reliable evidence; a name or ID alone isn't enough, and never grant access to find out who someone is. Confirm the method and destination, use that ID, and read the grant back.
- If the CLI doesn't support the change, explain, leave it pending and continue with other work.
