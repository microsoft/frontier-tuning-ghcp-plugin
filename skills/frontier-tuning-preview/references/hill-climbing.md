# Conduct a bounded, measured hill climb

**Outcome:** one accepted improvement or a supported decision to retain the baseline.

Agree the target check, checks that must hold, development/final-validation
split, model, strategy, maximum rounds and service-work budget.
Record selected IDs and group related cases before splitting.

| Stage | Work |
| --- | --- |
| Baseline | Run the same development cases repeatedly and review outputs and grading |
| Proposal | Choose one change linked to the observed failure |
| Trial | Apply the agreed candidate, verify its prompt/checks, then evaluate the same development cases |
| Decision | Compare against measured variation and guard criteria; retain or restore |
| Final validation | Evaluate the chosen result against the untouched final cases under the agreed plan |

Use [Evaluation](../playbooks/evaluation.md) and [Improve](../playbooks/improve.md)
for commands. Keep a task-local or conversational round ledger containing the
original and candidate prompt fingerprints, run IDs, scored coverage,
comparison method, decision and observed save/restore state.

Perform deterministic calculations through ordinary host tools when needed.
Record their method, seed where applicable, inputs and sample counts.
Report unknown variation when the baseline evidence is insufficient.
Check proposed instructions for copied sample text or answer keys before saving.

Each round stays within its approved scope. Stop at the agreed limit, a failed
or uncertain operation, exhausted useful changes, or the person's request.
Resolve unknown effects before further writes and ask before extra paid trials.
End with the exact retained revision and the evidence supporting that decision.
