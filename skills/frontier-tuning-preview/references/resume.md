# Resume from verified state

Resolve the person's exact ALE and skill from the conversation or handoff.
Use a directory page for a requested name lookup and ask about ambiguous
matches. Preserve full provider IDs.

Read the relevant current state:

```text
environments get "<ALE_ID>"
skills get "<SKILL_ID>" --show-rubrics
rubrics list --skill-id "<SKILL_ID>"
samples list
```

Use the [CLI prefix](cli.md#invocation). Filter sample results by the selected
skill and agreed role. Read known run IDs directly; bounded history helps
recover references when needed.

After reading, show the environment name, current stage/status, what is ready
or running, any missing evidence and one recommended next step using
[Conversation and decisions](conversation.md#progress).
Ask only about missing consequential context. Do not present an inventory
or create a document as a substitute for this chat summary.

| Observed state | Continue with |
| --- | --- |
| Partial setup | Verify completed resources and prepare the agreed missing pieces |
| Setup ready, confirmation missing | Present all prepared details and the Confirm setup / Change setup / Not now checkpoint |
| Setup confirmed and unchanged | Present the next evaluation plan and its separate cost-acceptance choices |
| Pending evaluation | `evaluate status "<RUN_ID>"`. Show the stage line first, such as **Baseline · Running**. Give the elapsed minutes from `createdAt` to the current UTC time. Compute them in the shell when it can read the clock, as in [While a run is in progress](../playbooks/tuning-flows.md#while-a-run-is-in-progress); otherwise subtract the two UTC times and show both. Show no results table. |
| Baseline ready | `evaluate results "<RUN_ID>" --samples --schema samples-v1`, then the [results table and usage](baseline-review.md), then review answers/grading and obtain the human next-step decision |
| Refinement pending/ready | `skills refine status` / `skills refine detail` on the exact ID |
| Candidate already evaluated | Read both results, compare, and obtain the decision |
| Model training pending | `tune status "<TUNING_ID>"` |
| Unknown write/submission | Reconciliation reads and an explicit unresolved status |
| Satisfactory baseline or retained candidate | Offer the supported Deploy procedure or retain without publishing |

The handoff keeps the goal, selected resources, original/current prompt,
rubric definitions, sample IDs and roles, requested settings, run receipts,
observed outcomes and decisions. State what the host retained and ask for
the missing reference when a new session lacks it.

Retain a cost acceptance only with its selected host response and exact plan.
Missing approval context is not permission to start another paid run.
Reading progress needs no new paid-work acceptance; resubmission does.
Keep stage confirmations separately from cost acceptance. Reuse them only
for unchanged reviewed content/results; CLI auto-approval supplies neither.

Re-read current content before editing or restoring. Preserve concurrent
changes for review. Continue only the remaining agreed work.
