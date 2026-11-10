# Evaluation failures and inconsistent progress

Evaluate and Optimize both diagnose a failed, partly failed or unexpected
evaluation run this way before submitting anything new.

Diagnose the exact run from its status, detail and diagnostics, preserving
successful sections and unread ones separately. Execution diagnostics use
the owning evaluation ID; generic job diagnostics are not a substitute.
Compare the effective skill, model, strategy and inputs with saved resources
before attributing a failure to an instruction edit.

Keep each observation's source and time, phase, resubmissions, expected,
completed and graded counts. Preserve the original submission receipt or
label the earliest observation separately from mutable Created timestamps.
Missing counters are unknown, not zero.

Repeated Executing-to-Submitting transitions with increasing resubmissions
mean not progressing even while status is Running and errors are empty.
That pattern does not establish whether infrastructure or configuration is
responsible. One changing timestamp, flat counter or status reversal is not
proof of recovery.

Status, job-list, results and diagnostics can lag or disagree, including a
Failed status returning to Running. Preserve previous errors with their
observation times rather than choosing one universally authoritative field.
Completed executions without numeric rubric scores provide no quality
baseline; diagnose grading separately from execution.

Inspect outer status, child failures, subsequent recovery, exact call IDs and
inputs, and any attempt/tree boundaries. A perfect grade can describe correct
failure handling while a prerequisite write failed. Submission retry counts
or repeated flattened entries do not themselves establish agent retries.
Keep unresolved grading/trace disagreements explicit rather than inventing
deduplication or per-check verdicts.

New diagnostic resources need the separate
[resource decision](conversation.md#human-checkpoints-between-stages).
Explain which hypothesis one proposed trial would distinguish; an unchanged
repeat tests only a transient fault. Never loop for reproducibility or
resubmit an unknown outcome.

A local waiting timeout does not establish that the job stopped. A
cancellation acknowledgement does not prove completion, and frozen
timestamps cannot distinguish cancellation from a stall. Preserve
source/time disagreements and verify only through supported reads.
Never automatically re-cancel, resubmit or schedule a spending loop.

For requested monitoring, agree read-only scope, cadence, stop conditions and
ownership separately. Review stale scheduled prompts before they can trigger
old recovery actions; do not silently change schedules.

Do not save raw provider data, such as answers, traces or diagnostics, merely
because diagnosis is difficult. When diagnosis can't resolve the failure,
[escalate](recovery.md#escalate) and include the failed reads,
status disagreements with their source and time, and the hypotheses still open.
