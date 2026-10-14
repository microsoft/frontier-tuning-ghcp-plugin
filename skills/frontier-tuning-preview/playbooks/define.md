# Setup: prepare the task

**Outcome:** a complete reviewed setup and the person's confirmation.
Use the [conversation contract](../references/conversation.md); a goal is
enough to begin, and routine Setup has no blanket approval gate.

## 1. Understand the task

Reuse the supplied goal and material. Ask what task the agent should help
people complete only when it is missing. Then resolve one consequential gap
at a time: required information, important exceptions or who should handle
uncertainty. Draft routine wording rather than requesting machine fields.

Identify the agent/environment by the name the person uses. Keep exact IDs
internally. Ask about an ambiguous existing-versus-new target through
[Onboarding](onboarding.md); otherwise continue the requested path.
Record the desired outcome and what must stay acceptable, such as accuracy,
tone or response time. A numeric improvement target is optional.

## 2. Prepare and review useful resources

Read relevant existing instructions, checks and examples before drafting.
Follow [Creation](creation.md), [Preparation](preparation.md) and
[Authoring](../references/authoring.md) for saves and read-back.

| Prepare | Help the person supply |
| --- | --- |
| Instructions | The procedure, required behavior and exceptions |
| Quality checks | What a useful, correct answer must satisfy |
| Examples | Realistic requests and the inputs needed to answer them |
| Knowledge/tools | The selected sources and supported runtime access |

Use one short draft review when a consequential choice remains; skip a
repeated review when the content was already supplied and accepted.
Preserve exact owner policy. Agent-authored drafts remain drafts until
actually reviewed. Optional SME contributions follow the supported
[access](../references/cli.md#contributors) and
[contribution review](../references/authoring.md#knowledge-and-provided-expertise).

Paid rubric/sample generation needs the cost-acceptance choice before its
first call. A host's research access does not prove the agent can retrieve
the same sources. Use [fast start](../references/fast-start.md) to resolve the
next action's real input path without blocking unrelated instruction saves.

## 3. Show what is ready

Present a compact chat summary after verifying saved state:

| Prepared | Show |
| --- | --- |
| Task and instructions | What the agent will do and the key exception behavior |
| Quality checks | What the evaluation will judge |
| Examples | Which requests will be tried and what they cover |
| Information and tools | The agreed input path, verified access and any unknowns |
| Proposed evaluation | Selected examples, model and repeat count; normally Simple and three repeats unless agreed otherwise |
| Next step | A specific missing prerequisite or cost acceptance for the evaluation |

Keep training and final-validation roles distinct in the underlying sample
records. A first useful evaluation need not be a complete training dataset.
Read a setup-quality report only when its supported route and exact ID are
known; an unavailable report is not a failed setup.

## 4. Confirm the complete setup

Present all details together before leaving Setup: routing description,
instructions and exception handling, quality checks, selected examples,
information/tool access, and the proposed model and evaluation scope.
Show the actual content or a readable reference to it; resource counts alone
are not a review. Resolve genuine missing prerequisites before calling it ready.

Use `ask_user` with **Confirm setup**, **Change setup**, and **Not now**.
Wait for the person's confirmation even when CLI commands are auto-approved.
For Change setup, ask which detail to revise, then review the updated complete
setup. For Not now, keep the drafts and remain at Setup.

Record the confirmed content/settings so materially changed setup is reviewed
again. Only after confirmation continue to [Baseline](evaluate.md), where
cost acceptance is a separate choice before the evaluation starts.
