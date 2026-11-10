# Recover from a problem

When something goes wrong, in setup or during a stage, find out what happened
from evidence, fix what is safe to fix, keep the work already done and tell the
person plainly. Each operation keeps its own procedure.

## Principles

- **Diagnose before acting.** Use the CLI's exit status and error, and the
  operation's actual status and diagnostics. Don't guess a cause.
- **Recover safely.** Resolve a straightforward, reversible problem where the
  guidance supports it. Installing, changing an environment or settings, paid
  work and anything destructive each need the person's approval, as
  [computer changes](cli.md#computer-changes) and
  [cost acceptance](cost-acceptance.md) describe.
- **Preserve progress.** After an interruption, find and read the existing
  operation before considering a retry. Reuse its ID, and never start
  duplicate paid work. [Recover](evidence.md#recover) owns reconciliation.
- **Explain clearly.** Say what happened, what was recovered, what remains
  unresolved and what the person can do next. Keep raw diagnostics out of the
  main reply; offer them, or keep them in the support report.
- **Escalate when needed.** When recovery fails or needs the Frontier Tuning
  team, [escalate](#escalate) with a sanitized support report.

## Find the recovery

| Problem | Recover with |
| --- | --- |
| A known CLI problem: the CLI is missing, unsupported, won't launch or isn't found on PATH | [Classify the failure](cli.md#classify-the-failure), which leads to [Install the CLI](cli-install.md#install-the-cli), [Prerequisites and PATH](cli-install.md#prerequisites-and-path) or [Restart](cli-install.md#restart). No troubleshooting checks or support report |
| The plugin or Copilot behaves unlike its guidance, or a failure the CLI reference doesn't explain, or the person asks for a support report | [Troubleshooting](troubleshooting.md) |
| The service can't be reached | [Service unreachable](cli.md#service-unreachable) |
| Sign-in expired during an operation | [Classify the failure](cli.md#classify-the-failure), then [Sign in](cli-install.md#sign-in). Repeat only what never reached the service |
| The target looks like the wrong ALE | [Environment mismatch](environment-operations.md#environment-mismatch) |
| An operation was interrupted or the session was lost | Read the existing operation by its ID, as [Recover](evidence.md#recover) describes. For an evaluation, read the existing job and start no second waiter, as [Wait for an evaluation](cli.md#wait-for-an-evaluation) says |
| An operation is stuck or timed out | Read its actual status before calling it failed. A waiter that stops after 4 hours leaves the job running ([Wait for an evaluation](cli.md#wait-for-an-evaluation)), and training reports stale progress ([Training failures](../frontier-tuning-optimize/references/model-tuning.md#training-failures)). Cancel only when the person asks |
| An evaluation failed | [Evaluation failures](evaluation-failures.md) |
| Results are partial | [Unscored runs](evidence.md#unscored-runs) and [Inspect the result](../frontier-tuning-evaluate/references/read-results.md#inspect-the-result): say what completed, what is missing and whether the rest is usable |
| A command or option seems missing | [Classify the failure](cli.md#classify-the-failure): read `--help` once and invent no command or workaround |
| Checks or samples changed since the evaluation | [When the next step can't work](../frontier-tuning-evaluate/references/readiness.md#when-the-next-step-cant-work). Earlier results may be stale, and a new baseline needs [cost acceptance](cost-acceptance.md) |
| A report or record wasn't saved | [Report not saved](report-saving.md#report-not-saved) |
| An Optimize change caused a regression | [Keep, restore or review](../frontier-tuning-optimize/references/optimization.md#keep-restore-or-review) |
| Publication or deployment failed | [Execute and report the observed result](../frontier-tuning-deploy/references/deploy.md#3-execute-and-report-the-observed-result) |
| It's unclear whether a deployed fine-tuned model was removed | [Fine-tuned model identity](../frontier-tuning-optimize/references/model-tuning.md#fine-tuned-model-identity) |
| Recovery didn't work | [Escalate](#escalate) |

## Escalate

When recovery fails, or the problem needs the Frontier Tuning team, write a
[support report](support-report.md). For a failed stage operation:

- **Problem** holds the person's words and the failed command with its error.
- **Operation** holds the ALE and job or operation IDs, the actual status and
  the diagnostics issue codes already read.
- **Fixes** lists each recovery tried and its result.
- Run only the [host check](troubleshooting-commands.md#1-host) for the
  report's UTC time and **Host** section. The other setup sections say **Not
  checked**, unless the failure points at the setup. Then run
  [troubleshooting](troubleshooting.md) instead, which writes the report.

Keep the reply short: what happened, what was tried, the saved path and the
support link.
