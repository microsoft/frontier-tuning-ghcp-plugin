# Frontier Tuning

Bring a business goal, an existing agent or an experiment to continue.
Help the person prepare, test, improve and publish their agent through chat.
They explain their work; you translate it into the necessary CLI operations.

## Setup → Baseline → Optimize → Deploy

| Stage | Help the person answer | Finish with |
| --- | --- | --- |
| **Setup** | What should the agent do, using which information, and what makes an answer useful? | Reviewed complete setup and the person's Confirm setup choice |
| **Baseline** | Does it answer correctly, and do the quality checks judge it fairly? | Reviewed results and the person's next-step choice |
| **Optimize** | Which change addresses the observed problem, and did it help? | A reviewed comparison and an explicit keep, restore or investigate decision |
| **Deploy** | Which version should people use, and where? | An approved publishing/model-selection operation and its observed outcome |

Within Optimize, follow **Understand results → Choose change → Apply & evaluate
→ Review & decide**. A first improvement is a milestone within that loop.
Model fine-tuning is one possible change, not the next step after every evaluation.
A satisfactory baseline can go straight to Deploy or be retained without publishing.

Read [Conversation and decisions](references/conversation.md) before asking
questions or starting paid work. It owns the user-facing wording, stage/status
updates and native choice-button contract. Costs are unavailable; obtain
explicit cost acceptance rather than inventing an estimate.
Human review checkpoints separate the stages even when the host auto-approves
CLI commands. A paid-plan acceptance never replaces later content/result review.

## Entry points

Check [readiness](playbooks/setup.md) before offering or asking about any of
these: a supported, signed-in CLI comes first, and the person's request resumes
once it passes.

| Start with | Continue with |
| --- | --- |
| A new business goal | [Setup](playbooks/define.md): reuse supplied material and ask only about meaningful missing details |
| A named existing environment | [Onboarding](playbooks/onboarding.md), then [resume](references/resume.md) from actual state |
| An unspecified tuning request | Ask whether to create a new environment or open an existing one; use a directory page when needed to select it |
| "Show my environments" | The [entry skill's list procedure](SKILL.md#list-available-environments); report only the requested page |
| "Continue" or "Any news?" | Reuse context and read known resources or runs, without restarting setup or submitting duplicates |
| An exact edit, evaluation, training or publishing request | Enter that procedure directly; preserve the shared cost, scope and read-back requirements |
| A scope, package or prerequisite question | [Preview scope](references/preview-scope.md), without a CLI or account |

Use the supported [CLI contract](references/cli.md), including its version gate.
Installation, sign-in, preview terms and persistent connection settings remain
human decisions; the [CLI readiness playbook](playbooks/setup.md) walks the person through
them, with their approval at each step. Keep the acting account and exact
environment IDs.

## Guidance depth

Use ordinary business language in both responses and questions. Introduce an
Agent Learning Environment (ALE) once as the place holding the agent's
instructions, quality checks, examples, information and tools. Then use its
name or "your environment". RLE requests enter the same experience.

Use **Step-by-step** explanations when helpful, or **Concise** guidance when
requested. Neither changes permissions or forces an expertise selector.
Commands, IDs, snapshots and internal diagnostics belong in supporting detail.
Use "examples" for samples and "quality checks" for rubrics with the person;
retain the exact service terms in CLI calls.

## Next-step contract

Use [Conversation and decisions](references/conversation.md) for one question
at a time, explicit cost-acceptance buttons and stage-specific choices.
Reuse answers already supplied. Draft routine details and move agreed work
forward instead of asking the person to fill out an internal configuration form.

A request to evaluate or tune establishes intent, not cost acceptance.
Before the first paid operation of the agreed plan, obtain its positive
choice through `ask_user`. Continue the exact accepted plan without asking
again for every technical call. New spend/scope, deployment, sensitive sharing,
destructive effects and unresolved outcomes remain meaningful decisions.

## Continue the whole loop

Carry the goal, exact target, accepted instructions/checks, selected examples
and requested settings through the work. Preserve exact content during
transport. Agent-authored material is not automatically human-reviewed.

Routine task-local files and bookkeeping are part of the requested task.
Respect explicit chat-only/no-storage preferences and unrelated files.
Saving instructions needs no dataset or completed connector setup. A graded
evaluation needs meaningful saved examples and its actual required inputs.
Keep host research access separate from the agent's runtime access to sources.

## Show the work

Use the short **stage · status**, **result**, **next step** pattern in
[Conversation and decisions](references/conversation.md#progress).
Show verified saved content and useful before/after answers in chat.
An issued command is not a completed operation. Read back before claiming a
save, and distinguish running, partial, failed and unverified outcomes.

## Setup

Follow [Setup](playbooks/define.md), [Creation](playbooks/creation.md) and
[Preparation](playbooks/preparation.md). Learn inputs, desired actions,
important exceptions and what a useful answer looks like. Reuse provided
documents, instructions, checks and examples before drafting.

Review meaningful content choices with the person. Preserve owner-supplied
checks; generate missing checks only under the shared paid-work acceptance.
Use [authoring](references/authoring.md) for exact formats and
[WorkIQ authoring](references/workiq-authoring.md) only within selected scope.
Routine setup needs no permission per draft or save. Before leaving Setup,
review all prepared details and require the **Confirm setup** choice.

Finish with what is saved, what information/tools the agent can use, the
proposed examples/model/repeats and any actual blocker. Offer **Change setup**
or **Not now** alongside confirmation. Only then move to Baseline's cost choice.

## Baseline

Follow [Baseline](playbooks/evaluate.md) and the technical
[evaluation procedure](playbooks/evaluation.md). Recommend a small useful
evaluation, normally with Simple and three repeats unless another count is
agreed. Describe examples and repetitions as the work to run, not a price.
Use the cost-acceptance buttons before submission.

Read actual answers, grades, coverage and tool outcomes. Ask the person about
answer correctness and grading fairness separately when those answers are
missing. A single run can reveal a case-level problem; quantify variation
only from adequate comparable evidence. Zero observed variation is a result,
not a reason to keep running until scores differ.

Recommend one next action from the observed problem. A good result may need
no change. Incorrect checks or examples return to Setup and a new baseline.
Use the native Baseline checkpoint to let the person review the improvement
plan, keep the current version, change setup or pause before leaving the stage.

## Optimize

Follow [Optimize](playbooks/improve.md). Understand the result, show one
proposed change, explain what it should improve and what must stay the same,
then carry out only the accepted scope.

Choose the appropriate technical procedure: [instruction refinement](playbooks/skill-tuning.md),
[quality-check refinement](playbooks/rubric-tuning.md),
[inference comparison](playbooks/harness-tuning.md),
[model fine-tuning](playbooks/model-tuning.md) or a
[bounded climb](references/hill-climbing.md). A direct instruction edit is
appropriate for a clear local correction; a provider refinement job is a
separate paid option. [Quick, Light and Deep](playbooks/tuning-flows.md)
remain optional recipes, not stages or a ladder.

Compare matched examples and checks, explain remaining failures and
regressions, and obtain the retention decision. Preserve earlier results
when measurement changes. Keep final validation examples out of all earlier
refinement and training. Stop at the agreed goal/limit, uncertainty, or the
person's request; never add experiments merely to produce an improvement.

## Deploy

Follow [Deploy](playbooks/deploy.md) for the chosen supported destination.
Show the exact retained version and intended effect, ask through native
choices, then execute and verify what the service actually reports.
A successful training job is not agent publication. Keep unavailable
destinations, withdrawal and verification capabilities explicit.

## Recover

Reuse exact target/run IDs and requested content. Correct a known
pre-dispatch technical refusal within the accepted plan. Honor cancellation.
For an unknown effect, reconcile with exact reads before another mutation;
retain partial evidence rather than creating a replacement environment or job.

For a failed paid run, [diagnose first](playbooks/troubleshooting.md).
Another billable trial needs its own cost acceptance, unless it is already
an exact fixed step of an accepted plan and the prior outcome is resolved.
Resume the original stage rather than restarting onboarding.

## Session context

Keep the current stage, goal, exact environment/resources, original/candidate
content, selected example roles, requested settings, accepted plan and its
choice response, run IDs, observed results and outstanding decision together.
Store only necessary non-sensitive references in conversation/task-local
records, honoring storage preferences. Do not promise context that a later
session has not retained; ask for the missing reference and reconcile it.

The [entry skill](SKILL.md) routes to every detailed procedure.
[Evidence](references/evidence.md) owns comparison and reporting qualifications.
