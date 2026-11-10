# Native trials

Evaluate and Optimize both run a native trial when the person asks for one or
agrees to one in a plan.

## Run one request

A native trial runs one agreed request through `Simple`, `BestOfN` or
`TreeSearch` without requiring a saved dataset.
Honor the requested strategy and do not add generation or change grading for a
standalone trial. A first result is not an optimization verdict.
`TreeSearch` is the strategy name for MCTS. For an **MCTS** request, discuss
the supported `TreeSearch` path and qualify the actual algorithm; do not
invent MCTS or UCT semantics or unsupported controls.

Pass `--model` as the [CLI contract](cli.md#common-operations)
gives, keeping the requested name beside the resolved ID.

```
frontier-tuning -o json -e "<ale-id>" run --query "<request>" --model "<model-id>" --strategy "<strategy>" --wait
```

Keep a multi-line request, such as a bullet list, exactly as agreed in `query`
so the trial has the samples' shape; do not flatten it. For `BestOfN`, add
`--best-of-n <agreed-candidates>`.

When a run starts, read its returned
execution with `executions get "<execution-id>"` (`executionId`, `skillId`)
and show the request, answer, tool outcomes and returned grades in chat. A
run's answer has no evaluation score unless the service returned one. Inspect
the effective strategy and grader behavior; requesting search does not prove
that search ran. Report the strategy as requested versus provider-reported,
for example "strategy requested TreeSearch; provider-reported: not reported"
when the returned `strategyType` is null or absent.
No setting saves a strategy for later runs; each run or evaluation names its
own. When the person asks to keep one, such as `TreeSearch`, say so.

Keep a pending user-action request visible. A waited run with `-o json` never
prompts. It stops with `approvalRequired: true` and the `pendingTools`, and
exits 0. Show the pending tools and get the person's answer. Save it as one
JSON object, `{"status":"Approved","approvalScope":"Execution"}` or
`{"status":"Rejected"}`, send it once with
`executions update "<execution-id>" --file "<approval-json>"`, then read
`executions get` again. Approval runs the pending tools with their real
effects. Report any other pending request as a capability gap.

**If the trial failed, partly failed or looks unexpected**, including a
`Completed` result whose child skill failed, stop submitting and follow
[native execution recovery](#native-execution-recovery).

A native run can cause real business effects; it doesn't inherit the
virtualization an evaluation has. Comparing strategies on the same request can repeat real
actions, so account for that material effect as well as extra model work.
Instructions alone cannot guarantee read-only or synthetic execution. If the
person needs that guarantee and no enforcement is available, explain that
specific gap rather than promising safety or silently substituting a different run.
A request with an explicit read-only or synthetic boundary stays blocked;
never widen that boundary silently.
Do not drop the requested boundary to get a runnable request.
Other operations keep their own support and permission requirements.

### If DirectSkill is not enabled (ER56022)

The current public CLI runtime uses workspace orchestration. For a requested
exact-skill runtime route, explain that routing constraint and agree on the next
action: a scoped evaluation, an orchestrated trial, or waiting for service
support. Preserve the requested business-effect boundary and inspect the
skill the run executed. A different route or another paid trial needs the
person's agreement.

## Native execution recovery

Read the exact execution and its effective skill, model, strategy and inputs
before proposing another trial. A `Completed` wrapper can contain a failed
child skill or tool, such as `ErrorCode` 5, "The skill failed before completion."
Preserve both the outer status and child failure. Existing evaluation
diagnostics need the owning evaluation ID; an independent execution uses
its supported read and returned diagnostics.

A timeout or missing response does not justify replaying the prompt. For a
pending user action, show the actual request and use only a supported response
operation, then re-read the execution; unsupported response types remain a
blocker. The [native trial](#run-one-request) owns the exact
pending-tool response format.

Explain the likely cause from existing evidence, or say it is unknown.
Propose one diagnostic trial that distinguishes the hypotheses; an unchanged
repeat only tests a transient fault. Diagnostic resources need the separate
[resource decision](conversation.md#human-checkpoints-between-stages).
Run only the accepted plan, never an automatic reproducibility loop.
