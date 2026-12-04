# Frontier Tuning CLI

`frontier-tuning --help` lists what the CLI can do, `<command> --help` gives
each command's syntax, options and effects, and the
[CLI documentation](https://aka.ms/ft-cli/start) covers them in full. Read
them to understand a capability before using it. This file only covers what
the help doesn't.

## Readiness

Run `frontier-tuning --version` once per session before other commands.
Release 1.0.17 or later is supported.

If the CLI is missing or too old, explain and ask before installing. Use only
the official installer: Windows `irm https://aka.ms/ft-cli/v1/ps1 | iex`,
macOS/Linux `curl -fsSL https://aka.ms/ft-cli/v1/sh | bash`. It also installs
Python 3.10+ if none is found and adds the CLI to `PATH`; say so when asking.
Verify with `--version`; if the app still can't find it, suggest restarting
the app.

For sign-in, check with `frontier-tuning auth check`. If sign-in is needed, ask
the user to run `frontier-tuning auth login --interactive` themselves: they
choose the account and accept or decline the preview terms. Never run the
interactive login yourself, never pass `--accept-preview-terms` and never set
`FRONTIER_TUNING_ACCEPT_PREVIEW_TERMS`.

## Calling the CLI

- Call `frontier-tuning -o json -e "<RLE_ID>" <command>`.
- A failed command exits nonzero; its output isn't an empty result.
- **Could not confirm the outcome** or "Submission outcome is unknown" means
  the write or job may exist.
- Writes aren't atomic: only a read-back shows what was saved.
- `--yes` skips a terminal prompt, not the user's approval. Pass it only where
  the command's help lists it.
- The service runs at most 5 evaluations at a time per user, across all
  environments. A
  start refused for that limit (`ER58026`, HTTP 429) isn't a failed
  evaluation: earlier jobs keep running and the rest didn't start.
- `health quality check` is the backend readiness assessment of the whole
  tuning environment.

## Tuning environments

People may also call a tuning environment an RLE or ALE. Names aren't unique.
`environments list` returns a limited number at a time, so a match may be in a
later part, fetched with `--continuation-token`.

`environments create` makes the new ID the config file's default, so create
with a task-local config file and keep passing it for that environment:
`frontier-tuning -c "<NEW_TOML_PATH_IN_TASK_FOLDER>" -o json environments create --name "<NAME>" --description "<DESCRIPTION>"`.
The file need not exist. A new tuning environment is empty.

A connector's labels decide where it works: Inference for `executions run`
and published skills, Evaluation for evaluations and Finetuning for tuning.
Managed mocks have only Evaluation and Finetuning, so a published skill can't
use them.

## Evaluation

```
frontier-tuning -o json -e "<RLE_ID>" evaluate start --skill-id "<SKILL_ID>" --base-model "<MODEL_ID>" --sample-id "<SAMPLE_ID>" --strategy "Simple"
```

There's no repeat option: submit the command once per repeat.
`evaluate list` and `evaluate status` can report a job's model by an internal
name that `evaluate start` rejects, such as `prod-gpt-61-sol` for a job started
with `gpt-6.1-sol`. To reuse an earlier job's model, pass the model you started
it with, or match the reported name, ignoring case, to an ID, name, alias or
display name in `models list`'s `evaluationModels`, or `trainingModels` when
that list is empty. Never pass an unmatched name: propose the listed model
you'd use and say the CLI can't confirm it's the same one.
In JSON, `evaluate results` returns every sample's answers and grades,
held-back ones included, unless `--samples --sample-id` names them, so a
plain read is unscoped. `evaluate list` and `evaluate status` give a job's
aggregate score without any sample, and `evaluate diagnostics` its grading
counts. `evaluate sample-results` returns every sample's request, answer and
grades unless `--sample-id` names one; its error for a finished job suggests
an unscoped `evaluate results --samples`.

## Listing samples while any may be held back

`samples list` prints every sample's full request, held-back ones included,
and a sample's `displayName` can be the start of its request. While any
sample is held back or the split is unknown, list samples only with the
command for the host's shell, copied exactly with only `<RLE_ID>` replaced. It
prints each sample's `id`, `skillId` and `label`. If it fails, report the
error; never rerun it without the filter. Once the split is known, read a
development sample's request with `samples get "<SAMPLE_ID>"`, one at a time.

```sh
py=''; for p in python3.14 python3.13 python3.12 python3.11 python3.10 python3 python; do "$p" -c '' >/dev/null 2>&1 && { py=$p; break; }; done; frontier-tuning -o json -e '<RLE_ID>' samples list | "$py" -c 'import json,sys;print(json.dumps([{"id":s.get("id"),"skillId":s.get("skillId"),"label":s.get("label")} for s in json.load(sys.stdin)],indent=2))'
```

```powershell
@(frontier-tuning -o json -e '<RLE_ID>' samples list | Out-String | ConvertFrom-Json) | ForEach-Object { $_ } | Select-Object id, skillId, label | ConvertTo-Json
```

## Pitfalls

- On Windows the shell can expand `%VAR%`, wildcards and special characters
  even in quotes, and quotes or apostrophes inside text such as `--prompt` can
  save nothing or cut the text without an error. In PowerShell, put such text
  in a single-quoted here-string variable and pass the variable; PowerShell
  treats curly quotes such as `’` as quote marks, so never use plain single
  quotes. In PowerShell before 7.3, or when `$PSNativeCommandArgumentPassing`
  is `Legacy`, also double any backslashes right before a `"` and write each
  `"` as `\"`, or the text is cut at the first one. File inputs, such as
  `samples upload` and `rubrics upsert --file`, avoid quoting; a file is input
  for the CLI, not a substitute for showing the content.
- `skills create --file` saves only the file's `## Prompt` section, up to the
  next `##` heading, so instructions with their own `##` headings are cut off
  without an error.
- `samples list` returns every skill's samples with their full text; filter by
  `skillId`. While any sample is held back or the split is unknown, list them
  only as [above](#listing-samples-while-any-may-be-held-back).
- `samples create` adds a new sample each time, so a save that seemed to fail
  may already exist, whole or cut off.
- `skills update --file` with a `Rubrics` array replaces every criterion; an
  empty one clears them.
- `rubrics generate` (or `skills generate-rubrics`) saves at once, without a
  preview, and rewrites every existing criterion while keeping its ID.

## Long-running jobs

Submit every job in the accepted plan first. Report every job ID and how long a
similar earlier job took, if known. Then choose how to follow each job by
whether the user is waiting for it, not by its type:

- **Its result is the conversation's next step and it has a waiter status
  command below**, such as an evaluation, a sample generation or a refinement
  the user is about to review: start one waiter per job, using the shell tool's
  asynchronous mode, attached to the session and not detached. The running
  waiter is the reply's move under the shared guide: say the results will
  arrive here when it finishes and that the user can ask for progress
  meanwhile, then end the turn.
- **Any other job**, such as fine-tuning, which runs for hours and has no
  waiter status command, or a job the user defers: report it and offer to
  check later. Start no waiter.
- **The host has no background commands:** report it, tell the user to ask for
  progress, and read status only when asked.

Never sleep or loop in the foreground.

Copy the waiter for the host's shell exactly, replacing only `<JOB_ID>`,
`<RLE_ID>` and `<STATUS>`, the job's status command: `evaluate status`,
`samples generations status` or `skills refine status`. It reads that status
every 60 seconds and prints the last status it read.

```sh
job='<JOB_ID>'; ale='<RLE_ID>'; interval=60; limit=14400; start=$(date +%s); out=''; py=''; for p in python3.14 python3.13 python3.12 python3.11 python3.10 python3 python; do command -v "$p" >/dev/null 2>&1 && { py=$p; break; }; done; while :; do reply=$(command frontier-tuning -o json -e "$ale" <STATUS> "$job") || { printf '%s\n' "$out"; exit 2; }; out=$reply; state=$(printf '%s' "$out" | "$py" -c 'import json,sys;s=json.load(sys.stdin);t=s.get("isTerminal") if isinstance(s,dict) else None;print("succeeded" if t is True and s.get("normalizedStatus")=="succeeded" else "terminal" if t is True else "running" if t is False else "unknown")' 2>/dev/null) || state=unknown; case $state in succeeded) printf '%s\n' "$out"; exit 0;; terminal) printf '%s\n' "$out"; exit 1;; running) ;; *) printf '%s\n' "$out"; exit 2;; esac; [ $(($(date +%s) - start)) -lt "$limit" ] || { printf '%s\n' "$out"; exit 124; }; sleep "$interval"; done
```

```powershell
$job = '<JOB_ID>'; $ale = '<RLE_ID>'; $interval = 60; $limit = 14400; $start = Get-Date; $out = ''; while ($true) { $reply = frontier-tuning -o json -e $ale <STATUS> $job | Out-String; if ($LASTEXITCODE -ne 0) { $out; exit 2 }; $out = $reply; $status = try { $out | ConvertFrom-Json } catch { $null }; if ($status.isTerminal -eq $true) { $out; if ($status.normalizedStatus -eq 'succeeded') { exit 0 }; exit 1 }; if ($status.isTerminal -ne $false) { $out; exit 2 }; if (((Get-Date) - $start).TotalSeconds -ge $limit) { $out; exit 124 }; Start-Sleep -Seconds $interval }
```

| Exit | Meaning | Next |
| --- | --- | --- |
| 0 | Succeeded | Evaluation: read and report the results as Evaluate says. Sample generation: read the candidates with `samples generations items "<JOB_ID>"` and show them before saving any, as Setup says. Refinement: read `skills refine detail "<JOB_ID>"` and review it before applying, as Optimize says |
| 1 | Another terminal status, such as failed or cancelled | Report the printed status; for an evaluation, also read `evaluate diagnostics "<JOB_ID>"` once. Read no results; start no new job |
| 2 | Unknown status, or the status read failed | Report the printed status and job ID; read no results; claim no completion |
| 124 | Still running after 4 hours | Report that the job continues on the service; never resubmit; read it when asked |

Never read or wait on a waiter's output yourself; the host delivers it when the
waiter exits. Answer a progress question with one status read, plus one
diagnostics read while an evaluation is running (below), and never start
a second waiter for the same job. After a resumed session, or a waiter that
stopped without a report, read the existing job; never resubmit it.

For a running evaluation, read `evaluate diagnostics "<JOB_ID>"` once. Report
the phase, samples run and graded out of the total, and time since the start.
Judge progress from those counts, not `lastProgressDateTime`, a heartbeat that
moves even when stalled. When little or nothing is done long after the start,
say so plainly rather than calling it stuck; offer to check again, and cancel
or resubmit only when asked. If diagnostics fails or isn't enabled, answer
from the status alone and say counts aren't available; don't troubleshoot it.
Label a score so far partial; it isn't the result.

## Failures and recovery

For a failed evaluation, read `evaluate diagnostics` once. For an unknown
outcome, read state and never resubmit. For anything else, see
[troubleshooting](#troubleshooting).

# Troubleshooting

Use this when Frontier Tuning isn't working and [CLI recovery](#failures-and-recovery) doesn't explain it.

- Start from the symptom and the failed command. Use read-only checks: `--version`, `auth check`, command `--help`, job status and diagnostics. Tell apart launch, sign-in, access, service and run failures.
- If the plugin's instructions seem stale, check for duplicate or outdated plugin installations; don't remove anything automatically.
- Never open credential caches, tokens or Copilot config files.
- Propose the smallest fix, explain its effect and get approval before changing anything. Check state before repeating a write or paid run; a timeout doesn't prove the work stopped.
- If unresolved, say what failed, what you checked, what's unknown and the next step. Before sharing a support report, remove credentials, tenant details, personal IDs, home paths and private content, and let the user review it.
