# Inspect one Evaluate example

Use this when the person asks what the agent actually did on an example after
an Evaluate. Evaluation results hold the prompt, answer, scores and the check's
reasoning, but no execution ID, steps or tool calls, and `executions list` omits
evaluation runs. So the graded run's steps cannot be shown. A fresh run of the
same prompt shows its own steps.

## 1. Offer the re-run

Read the example's `execution.userQuery` from
`evaluate results "<job-id>" --samples --schema samples-v1`, and
`baseModelName` and `harnessStrategyType` from `evaluate status "<job-id>"`.
Pass the query unchanged, line breaks included, as one literal argument.
`executions run` has no skill option. Routing picks the skill, so keep the
routing text in the query.

A re-run is not virtualized like an evaluation: its tools act for real and can
repeat actions such as sending a message or changing a record. Read the tools in
`environments get "<ale-id>"`. Name any that can send, write or delete in the
question; a destructive effect needs its own decision. If the person needs a
read-only or synthetic run, say it can't be enforced and don't run.

Offer the re-run as the cost question [Evaluate](../SKILL.md#evaluate)
requires before native inference. Ask it with `ask_user` with no chat-only turn
first. Include the example name, model and
strategy in that question. Also say in it that the graded run's steps are
unavailable, that this fresh run can differ and that its tools act for real.

## 2. Run once and read it

```sh
frontier-tuning -o json -e "<ale-id>" executions run -q "<prompt>" --model "<model>" --strategy "<strategy>" --wait
frontier-tuning -o json -e "<ale-id>" executions get "<executionId>"
```

Report a failed run; never retry it without a new choice.

## 3. Show what it did

Label it first: "A fresh run of the same example, not the graded run, so it can
differ." Say why the graded run can't be shown. Then:

| Part | Source |
| --- | --- |
| Steps | A table of `skillExecutions` and `toolExecutions` by `startDateTime`: step, name, status, latency |
| Tool calls | `displayName`, `status` as returned and `latencyMs`, or completed minus start time when null; a few words on the result |
| Skill routing | The skill that ran, and whether it is the example's skill |
| Timing | `startDateTime` to `endDateTime` |
| Final answer | `response` |
| Errors | Each tool not `Completed` with its status and error; a `Completed` tool whose output reports an error, keeping its status and saying the error is read from the output; `errorResponse`, `timedOut`, `interruption`. Otherwise "No errors reported." |

`people__` and `Me` tools return identity data, so give only the tool name and
call count, never inputs or output. Omit `createdBy` and the re-run's usage.
Then compare it with the graded answer and the check's reasoning in one sentence.
