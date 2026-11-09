# Guide the person through decisions

## Questions

Use the host's native `ask_user` tool for a question that needs an answer.
Give short choices when useful so the person can click an answer. Ask one
question at a time; reuse facts and choices already in the conversation.
Use free-form input for the business goal or an exception you cannot infer.
Never fabricate a selection, human review or approval.

| Stage / missing decision | Example question | Choices when appropriate |
| --- | --- | --- |
| Entry without a target | "Would you like to create a new environment or open an existing one?" | Create a new environment; Open an existing environment |
| Setup goal | "What task should the agent help people complete?" | Free-form |
| Setup exceptions | "What should it do when the information is missing or an exception comes up?" | Ask for more information; Refer to a person |
| Setup completion | "Please review the instructions, quality checks, examples, information and tools, and the evaluation plan. Is this setup ready?" | Confirm setup; Change setup; Not now |
| Baseline answer review | "Does this answer handle the request correctly?" | Yes, the answer is right; The answer needs changes; I'm not sure |
| Baseline grading review | "Does this quality check judge the answer fairly?" | Yes, the check is fair; The check needs changes; I'm not sure |
| Optimize proposal | "This change addresses the missing-receipt mistake. Would you like to use it?" | Use this change; Change the proposal; Keep the current version |
| Optimize result review | "Here is what changed and what still needs attention. Which version would you like to keep?" | Keep this version; Restore the previous version; Review more detail |
| Deploy | "Publish this version of Travel Helper to Microsoft 365 Copilot?" | Publish this version; Not now |

These are examples, not a questionnaire or a required script. Ask only
questions whose answers affect the task. Make choices fit the actual
capabilities: offer restoration only when the previous state and a supported
restore are available. An answer of "I'm not sure" calls for explanation or
inspection, not an invented positive review.

If an ordinary question tool is unavailable, ask the missing business question
in chat and wait. Paid work and deployment use the stricter gates below.

## Human checkpoints between stages

**Auto-approved CLI commands are not human approval of a tuning step.**
These checkpoints remain required in auto/autopilot mode. Never select an
answer on the person's behalf, infer review from a successful command, or
let command auto-approval advance the journey. If the host cannot collect a
human choice, pause at the checkpoint.

| Handoff | Review with the person | Native choices |
| --- | --- | --- |
| Setup to Baseline | All prepared details and the proposed evaluation; let the person inspect the actual instructions, checks and examples, not only resource counts | Confirm setup; Change setup; Not now |
| Baseline to Optimize | Actual answers, grading, main weaknesses and the proposed next step | Review improvement plan; Keep current version; Change setup; Pause here |
| End of an Optimize round | The change, before/after results, regressions and uncertainty | Keep this version; Restore the previous version; Review more detail |
| Into publication or persistent model selection | The retained version, destination and actual effect | Publish this version / Not now; Use this model / Not now |

Setup confirmation is a content/readiness decision, not paid-work acceptance.
After **Confirm setup**, move to Baseline and collect its cost choice before
running. **Change setup** asks which detail to revise, then presents the
complete updated setup for confirmation. **Not now** preserves the draft.

After Baseline review, **Review improvement plan** permits preparing that
plan, not executing a paid experiment. **Change setup** returns to Setup and
a new confirmation. Keeping a version does not approve publishing it.
An accepted multi-operation plan does not waive these human stage checkpoints.

Reuse an already-recorded confirmation only for the same unchanged setup or
reviewed result. Material edits invalidate the affected checkpoint. Direct
requests for an individual operation retain their scoped review and cost
choice; they do not require recreating completed stages.

## Cost acceptance

Before evaluation, native inference, rubric/sample generation, provider
refinement or model fine-tuning, show one bounded plan: the task, exact target,
proposed change if any, selected examples, model, repetitions/jobs and any
follow-up evaluation it includes. Explain it in the person's terms.
Retain the exact CLI identities/settings internally.

**Cost is not available.** Say that the operation may incur charges.
This is acceptance of unknown cost, not a budget, estimate or guarantee.
Do not invent amounts, price ranges, free work, savings or an ETA.
Case/repetition counts describe scope. After a completed Baseline evaluation,
report its measured usage as [What this run used](baseline-review.md#what-this-run-used).
Those counters are not a monetary cost. Report no usage figures for other
operations.

Call `ask_user` with the plan-specific question and these choice labels:
Include **Cost is not available. This may incur charges.** in the question
itself, even if the preceding chat summary already explained the cost.

```json
{
  "question": "Baseline: Run the 6 agreed examples 3 times for Travel Helper? Cost is not available. This may incur charges.",
  "choices": ["Accept cost and run", "Not now"]
}
```

Use the actual stage, task and accepted scope in place of the example.
Proceed only when the host returns the **Accept cost and run** choice for
that plan. A generic "yes", "continue", earlier task request, free-form change
request, silence, dismissed prompt or CLI `--yes` flag is not that selection.
Never answer the choice yourself or infer it from a tool/service response.
If the host reports whether an answer was selected or typed, require a
selected choice. "Not now" leaves the prepared work saved and starts no paid job.
For a generic typed "yes", explain that the cost choice is still pending and
pause with the prepared plan. Re-offer the buttons when the person asks to
continue. A request to change the plan returns to that decision; never accept
the old scope implicitly.

If `ask_user` or its choice interface is unavailable, keep the plan ready,
explain that cost acceptance could not be collected, and stop before paid work.
Text that merely looks like buttons is not an interactive choice.

Keep the accepted plan and selected response together. Carry the same fixed
plan through its necessary calls and read-backs without repeated cost prompts.
A material scope/model/target change, an extra run or a failed-run diagnostic
trial needs a new plan and choice. Resolving the actual output-model ID of an
already-accepted train-and-evaluate plan is routine continuation.

Setup drafting and agreed resource saves need no blanket approval step.
Paid generation during Setup still uses this cost gate. Sensitive sharing,
destructive effects, installation, sign-in and service permissions remain
separate decisions; cost acceptance grants none of them.

## Deployment acceptance

Show the exact version, destination and effect before a publish or persistent
model-selection change. Use `ask_user` with **Publish this version / Not now**
or **Use this model / Not now**, respectively. Wait for the positive selected
choice; if choice collection is unavailable, keep deployment pending.
Explain unavailable cost information and material effects rather than implying
deployment is free. A previous evaluation/training acceptance does not approve
publication or persistent model selection.

## Progress

At entry, after a meaningful operation and when waiting for a decision, show:

| Line | Example |
| --- | --- |
| **Stage · status** | **Baseline · Running** |
| What happened / is ready | "The six examples are being evaluated. The instructions and quality checks are saved." |
| Next step / needed input | "Next, we'll review the answers and any mistakes." |

Use the environment's name so the person knows which work this describes.
Say Ready for review, Waiting for your choice, Running, Completed or Needs
attention according to actual evidence. Keep the next step specific and
distinguish a recommendation from work already started.

Explain "quality checks", "examples", "instructions" and "model training"
instead of exposing rubric IDs, sample roles, harnesses or service-read jargon.
Keep exact IDs and commands in supporting detail when requested or useful.
Show a few actual before/after answers rather than an unexplained score dump.
Keep failures, unanswered questions and missing grades explicit in plain words.

After `evaluate start`, start one background waiter per job, as
[the CLI contract](cli.md#wait-for-an-evaluation) describes, and end the
turn. The host reports when a waiter exits; read results only then, and
make no status reads of your own while it runs. The host may hold a progress
request until the waiter exits. Whenever it arrives, answer it with one status
read that shows the stage, the actual status and the elapsed time from the
job's `createdAt`. A host without background commands has no waiter: report
the status that the start returned, say that you will check the job when the
person asks, and read it only then. Never invent a progress percentage or
completion time. Pausing the conversation does not cancel a job already
running. Cancellation needs an explicit request and verification through its
supported route.
