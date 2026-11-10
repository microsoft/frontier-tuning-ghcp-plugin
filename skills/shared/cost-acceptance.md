# Cost disclosure and human approval

This contract covers evaluation, native inference, provider refinement and model
fine-tuning. It also covers rubric generation during Evaluate and provider
generation of rubrics or samples during Optimize.
During Setup, authoring and generation of instructions, rubrics and samples use
generation, content, write and privacy approvals instead of cost questions.

Before a covered operation, show one bounded plan: the task, exact target,
proposed change if any, selected examples, model, repetitions and jobs, and any
follow-up evaluation it includes. Explain it in the person's terms.
Retain the exact CLI identities and settings internally.

<a id="show-the-plan"></a>

On a host that hides chat from a turn that calls `ask_user`, as the Copilot app
does, show the plan and where the work stands in a chat-only turn, as
[proposal review](conversation.md#review-a-proposal) describes, and ask the cost
question after the person's reply. That turn asks no native question, so ask a
separate decision, such as a [hold-back](hold-back.md), in an earlier turn that
ends after its answer, with a line in that question saying the plan follows
their next message. When a reply leaves a recommended choice such as the
hold-back unanswered or declined, and that changes the plan, show the changed
plan in a fresh chat-only turn before the cost question.
[Inspect one example](../frontier-tuning-evaluate/references/inspect-example.md)
puts its whole plan in its cost question instead.

Before running that plan, visibly disclose **Cost is not available. This may
incur charges.** and obtain explicit human approval.
The unavailable-control route below changes only the approval input channel,
not the disclosure or human approval requirement.
Approval accepts an unknown cost. It is not a budget, price estimate or guarantee.
Do not invent amounts, price ranges, free work, savings or an ETA.
Case and repetition counts describe scope. After a completed Evaluate evaluation,
keep its measured usage available as [What this run used](../frontier-tuning-evaluate/references/results-review.md#what-this-run-used).
Before another evaluation, put the
[usage estimate](../frontier-tuning-evaluate/references/run-evaluation.md#usage-estimate-for-the-next-run) in the
question, before the cost sentence. These counters are not a price
([why](../frontier-tuning-evaluate/references/results-review.md#cost)).
Report no usage figures for other operations.

## Preferred native choice

Call `ask_user` with the plan-specific question and the choice labels below.
Include **Cost is not available. This may incur charges.** in the question
itself, even if the preceding chat summary already explained the cost.

```json
{
  "question": "Evaluate: Run the 6 agreed examples 3 times for Travel Helper? Cost is not available. This may incur charges.",
  "choices": ["Accept cost and run", "Not now"]
}
```

Keep the choice labels exactly as shown. Adapt only the question to the actual
stage, task and accepted scope.
Accept a human-selected **Accept cost and run** for that plan. If the host
reports selection versus free-form input, use that distinction for this native
route. A selected-looking response that the host identifies as an agent or
autopilot guess is not human approval. Use only provenance the host supplies;
do not invent a human selection.

## When the native control is unavailable

If `ask_user` or its human-choice interface is unavailable, including a
"user is not available" result or an autopilot-generated answer, submit nothing.
Preserve the pending plan and end the turn in visible chat with:

1. The plan's identifying name, and its bounded scope unless its chat-only
   turn already showed it.
2. **Cost is not available. This may incur charges.**
3. A clear route such as "To approve this unchanged plan, reply in your next
   message: Accept cost and run. Or reply: Not now."

Don't call the control again for the same pending plan, or require it after
the person uses this route; that plan's approval comes through this route. A
later new plan, such as a retry or a changed scope, needs its own disclosure
and a reply after it. Ask through the control again, and use this route if
it's still unavailable.
If chat alongside a question is hidden, send this explanation in a response
with no question call.
Only a subsequent explicit human user message accepting the disclosed cost and
run, such as **Accept cost and run**, can approve the pending unchanged plan.
A tool answer or an agent-generated or autopilot-generated message cannot use this route.
If the host cannot distinguish human input from generated input, keep the
operation pending and explain that limitation.

## Approval scope

| Response or state | Action |
| --- | --- |
| One clearly identified pending unchanged plan and explicit human cost approval | Run only that plan, once. |
| Several plans could match | Ask the person to identify the plan before starting any paid work. |
| Generic "yes", "continue", silence, a dismissed prompt, an earlier task request or CLI `--yes` | Keep cost acceptance pending. Explain the explicit approval route without looping on the control. |
| **Not now** | Preserve prepared work and start no paid job. |
| A material target, model, scope, repetition or job-count change | Disclose the revised plan and collect fresh approval. Old approval does not cover it. |

Keep the accepted plan and human approval together. Mark that approval consumed
when its agreed work is submitted; a repeated approval message starts no
duplicate job. Carry the same fixed
plan through its necessary calls and read-backs without repeated cost prompts.
A material change of scope, model or target, an extra run or a failed-run
diagnostic trial needs a new plan and choice. Resolving the actual output-model ID of an
already-accepted train-and-evaluate plan is routine continuation.

Drafting and agreed resource saves can proceed within the requested scope.
Sensitive sharing, destructive effects, installation, sign-in and service
permissions remain separate decisions; cost acceptance grants none of them.
