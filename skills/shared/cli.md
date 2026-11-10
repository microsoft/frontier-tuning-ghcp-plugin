# CLI use and readiness

Use the Frontier Tuning CLI public connection
([documentation](https://aka.ms/ft-cli/start)).

## Readiness

Skip readiness for concept-only questions and chat drafts; the
[domain model](domain-model.md) explains concepts. An ALE's or job's state needs
service reads. Before the first CLI use, check the version once per session in
its own shell call and reuse it across stages. Check again after the person
says they installed, upgraded or restarted, or when a shell call reports the
CLI launcher itself missing.

Run `frontier-tuning auth check` separately, only after a supported version:
after install/upgrade, for readiness-only work, to confirm a command's sign-in
or preview-terms error, or after the person says they signed in. Ordinary
service commands handle authentication themselves. After the sign-in handoff,
rerun only `auth check`.

`auth check` checks local sign-in, not service access. On exit 0 a
readiness-only request ends there; otherwise continue the original request.

### Version gate

Continue only on a release version 1.x at or above **1.0.17**, excluding
pre-releases such as `1.0.17rc1` or `1.1.0b2`.

```sh
command frontier-tuning --version
```

```powershell
frontier-tuning --version
```

The output starts with `frontier-tuning, version X.Y.Z`. Compare the numbers
one at a time, not as text: 1.0.9 is below 1.0.17, and 1.0.100 is above it.

## Read the acting identity

Read signed-in claims only when the requested operation must bind the tenant
and caller. Ordinary service reads do not need this extra check. Use the
existing approved `$SessionConfig`, or omit `-c` for normal configuration:

```powershell
frontier-tuning -c $SessionConfig auth whoami -o json
```

Use `tid` as `$TenantId` and `oid` as `$CallerId` only when both are nonempty
GUIDs and match the confirmed resource tenant and acting caller. `upn` is
display information, not recipient resolution. This can use existing sign-in;
it is not an offline capability probe or independent directory, access or
consent proof. Missing or mismatched identity blocks dependent writes.
Follow [failure handling](#classify-the-failure), keeping the intended account.

## Classify the failure

Capture exit status, stdout and stderr separately and check the exit before
parsing JSON. Only the sign-in row below starts sign-in.

| Evidence | Response |
| --- | --- |
| The shell reports `frontier-tuning` itself missing, such as `command not found` or `CommandNotFoundException` | [Install](cli-install.md#install-the-cli) with approval. |
| Version 0.x, below 1.0.17, a pre-release, or a newer major version | Offer the supported 1.x [installer](cli-install.md#install-the-cli); for a newer major, explain that this replaces it. |
| Version output unreadable | Report it and ask; another program may own the name, so do not install. |
| Exit 127 alone, a missing child dependency/interpreter, a non-executable launcher or an ambiguous launch failure | Report the observed failure, not a missing CLI. |
| Missing or expired sign-in or pending terms, by meaning, such as `Not signed in`, `AuthenticationRequired`, `Session expired`, `Preview terms must be accepted` or a request to run `auth login` | Confirm with `auth check`, then [sign in](cli-install.md#sign-in); go there directly when `auth check` reports signed out. |
| `auth check` fails for any other reason | Report the sanitized failure and its guidance, then stop. Run no other diagnostics. |
| Access or Environment-role denial | Keep the acting account and exact target; report the required role and ask the owner; do not try an alternative write form. |
| Usage error (exit 2) | Read the command's or group's `--help` once; run a listed command only for the same operation, or report the gap. |
| Another nonzero business exit | Report the failed read or operation, not an empty result. Do not automatically upgrade, fall back or retry. |

After sign-in, repeat a read, or a command refused before dispatch
(`Not signed in` or `No valid token`), under its existing approval. For a
mutation or submission with an ambiguous outcome, including an API 401,
[reconcile the exact effect](evidence.md#recover) first; `executions run --wait`
submits before waiting, and unresolved paid work needs a new choice.

### Service unreachable

A network error, a timeout, or a proxy or certificate failure means the CLI
didn't reach the service. When `auth check` passes, the problem is the
connection or the service, not sign-in.

1. Report the failure with its first error lines. Retry nothing
   automatically, and never report it as an empty result.
2. A write or submission that failed this way has an unknown effect. Once the
   service answers, read the exact target before any retry, as
   [Recover](evidence.md#recover) describes.
3. Ask the person to check their network, a VPN or proxy that blocks the
   service, or another network, and to say when to try again.
4. Then repeat the read once. If it still fails, offer to
   [escalate](recovery.md#escalate).

## Invocation

Invoke the installed `frontier-tuning` with host shell tools, one business
command per call, so each exit status and output belong to one operation.
Never chain independent reads in a script or pipeline; the
[evaluation waiter](#wait-for-an-evaluation) is the one exception.
[Environment operations](environment-operations.md) owns targets,
[reviewed intake](skill-save.md#skill-creation-and-reviewed-intake)
and the [Create an ALE](environment-operations.md#create-an-ale) config. Other
ALE operations pass the exact ID and request JSON output:

```text
frontier-tuning -o json -e "<ALE_ID>" <command>
```

Pass input strings as literal arguments and preserve multiline text. Keep the
acting account and transport; resolve a conflict rather than switching
silently. Never read or print pip/CLI configuration or credential caches, or
supply tokens such as `FRONTIER_TUNING_TOKEN`; the approved non-secret
creation config is allowed.

## Common operations

Use these bindings, or read an unlisted command's `--help` once first.
Take syntax and file formats from them, not web pages.

| Purpose | Command |
| --- | --- |
| Assess saved environment preparation | `health quality check` |
| Read a saved skill and its checks | `skills get "<SKILL_ID>" --show-rubrics` |
| Generate initial rubrics for a saved skill | `rubrics generate --skill-id "<SKILL_ID>" --yes`, then `rubrics list --skill-id "<SKILL_ID>"` |
| Add checks or change several | `rubrics upsert --skill-id "<SKILL_ID>" --file "<RUBRICS_JSON>"` ([format](environment-operations.md#rubric-edits)) |
| Change or read one check | `rubrics update "<RUBRIC_ID>" --skill-id "<SKILL_ID>"` with only the changed options; `rubrics get "<RUBRIC_ID>" --skill-id "<SKILL_ID>"` |
| Delete a check | `rubrics delete "<RUBRIC_ID>" --skill-id "<SKILL_ID>" --yes` |
| Edit one evaluation example | `samples update "<SAMPLE_ID>" --prompt "<PROMPT>"` |
| Choose the model for `evaluate start --base-model` or `run --model` | Pass the exact `TrainingModels.Id` from `models list`; for a fine-tuned model, its `IsFineTuned: true` row's `Id`. A `Name` fails with HTTP 400 `ER07011` before any job exists; correct it and resubmit once. Keep the requested name beside the ID; substitute no other model |
| Propose a refinement | `skills refine start --skill-id "<SKILL_ID>" --mode instruction` (or `rubrics` or `both`) with one `--sample-id` per requested ID. A positive `limit`, with a documented default of 10, caps how many are kept, with no guarantee which |
| Apply a refinement | `skills refine apply "<REFINEMENT_ID>" --skill-id "<SKILL_ID>" --yes` applies the run's whole mode, with no partial or refinement-only undo; `rubrics` mode replaces the whole rubric set. It maps only Name, Description, Prompt and Knowledge, not `SkillDefinition.Tools`, and returns 404 for a superseded-API run |
| Cancel an evaluation the person asked to stop | `evaluate cancel "<JOB_ID>" --yes`, then `evaluate status "<JOB_ID>"` |
| Read archived instructions | `skills versions list "<SKILL_ID>"`; `skills versions get "<SKILL_ID>" "<VERSION_ID>"` |
| Roll back a whole skill | `skills versions rollback "<SKILL_ID>" "<VERSION_ID>" --yes`, where the tenant enables versioning, saves that version's definition, rubrics included, as a new current version |

`-o json` camelCases metadata, such as `OverallScore` to `overallScore`.
Embedded tool arguments and results keep their names.
`-o json-legacy` preserves every name.

## Result interpretation

Retain an asynchronous `operationId` and follow its returned status and
recovery guidance. In `samples-v1` evaluation results, inspect `aggregate`,
`samples`, requested and unmatched IDs, responses and grading. Apply the
coverage, rubric and metering qualifications in comparison `warnings`.

## Wait for an evaluation

Submit every `evaluate start` in the accepted plan first, then start one waiter
per returned job in the shell tool's asynchronous mode, attached to the session
and not detached. Copy the form for the host's shell exactly, replacing only
`<ALE_ID>` and `<JOB_ID>`. It reads `evaluate status` every 60 seconds and
prints the last status it read.

```sh
job='<JOB_ID>'; ale='<ALE_ID>'; interval=60; limit=14400; start=$(date +%s); out=''; py=''; for p in python3.13 python3.12 python3.11 python3.10 python3 python; do command -v "$p" >/dev/null 2>&1 && { py=$p; break; }; done; while :; do reply=$(command frontier-tuning -o json -e "$ale" evaluate status "$job") || { printf '%s\n' "$out"; exit 2; }; out=$reply; state=$(printf '%s' "$out" | "$py" -c 'import json,sys;s=json.load(sys.stdin);t=s.get("isTerminal") if isinstance(s,dict) else None;print("succeeded" if t is True and s.get("normalizedStatus")=="succeeded" else "terminal" if t is True else "running" if t is False else "unknown")' 2>/dev/null) || state=unknown; case $state in succeeded) printf '%s\n' "$out"; exit 0;; terminal) printf '%s\n' "$out"; exit 1;; running) ;; *) printf '%s\n' "$out"; exit 2;; esac; [ $(($(date +%s) - start)) -lt "$limit" ] || { printf '%s\n' "$out"; exit 124; }; sleep "$interval"; done
```

```powershell
$job = '<JOB_ID>'; $ale = '<ALE_ID>'; $interval = 60; $limit = 14400; $start = Get-Date; $out = ''; while ($true) { $reply = frontier-tuning -o json -e $ale evaluate status $job | Out-String; if ($LASTEXITCODE -ne 0) { $out; exit 2 }; $out = $reply; $status = try { $out | ConvertFrom-Json } catch { $null }; if ($status.isTerminal -eq $true) { $out; if ($status.normalizedStatus -eq 'succeeded') { exit 0 }; exit 1 }; if ($status.isTerminal -ne $false) { $out; exit 2 }; if (((Get-Date) - $start).TotalSeconds -ge $limit) { $out; exit 124 }; Start-Sleep -Seconds $interval }
```

| Exit | Meaning | Next |
| --- | --- | --- |
| 0 | `normalizedStatus` is `succeeded` | Read `evaluate results "<JOB_ID>" --samples --schema samples-v1` and report it under the owning stage, unless that stage limits the read |
| 1 | Another terminal status, such as failed or cancelled | Read `evaluate diagnostics "<JOB_ID>"` once and report it; read no results; propose no new paid run; for a failed job, offer to [diagnose why it failed](evaluation-failures.md) |
| 2 | `isTerminal` is null or missing, or the status read failed | Report the printed status and the job ID for investigation; read no results; claim no completion |
| 124 | Still not terminal after 4 hours | Report that the job, by ID, continues on the service; never resubmit; read it when the person asks |

After starting the waiters, end the turn at once; never read, wait on or poll
the waiter's output with the shell's read tool. The host delivers the output
when the waiter exits; until then make no status reads of your own. The host
may hold the person's messages until then, so promise no answer while it runs.

Answer a progress request with one foreground `evaluate status` read; never
start a second waiter for the same job, even after one exited. When that read
shows the job failed, follow the exit 1 row in that turn.

A host without background commands has no waiter. Report every
`evaluate start` receipt as the current status, tell the person to ask for an
update, and end the turn. Read `evaluate status "<JOB_ID>"` only after they
ask, even if they asked to see results when the run finishes. After a resumed
session, or a waiter that stopped without a report, read the existing job;
never start another evaluation.

## Publication and model selection

[Deploy](../frontier-tuning-deploy/references/deploy.md) owns the procedure. The CLI has no unpublish.

| Command | Contract |
| --- | --- |
| `models set "<MODEL_ID>" --enabled` | Adds a persistent inference choice for skill responses. Enabling one model does not disable other models or make it the default. |
| `models set "<MODEL_ID>" --disabled` | Removes it from the enabled set, not its deployment. |
| `models list` | Reads the catalogue and enabled state. `--fine-tuned` lists only `IsFineTuned: true` rows; none links a model to its training job or checkpoint. |
| `skills publish "<SKILL_ID>"`; `environments publish` | Publish the selected skill; publish the ALE to Microsoft 365 Copilot. |
| `tune delete` | Removes a job's training data, not its record or model deployment. |
| `models delete` | Deletes a deployed fine-tuned model. No skill runs it; explain that and leave it to the person. |

## Computer changes

Ask at the moment of each computer change: installing or replacing the CLI or a
prerequisite, editing PATH or settings, or opening a terminal. Explain the
action and its effect plainly. Neither the original tuning request nor approval of a previous
change, including an earlier installation, authorizes it. No `sudo`, elevation
or stopping another process; give manual steps where administrator rights are
needed.

Offer a yes labelled for the action, **I'll do it myself** and **Not now**, in
that order. On no answer, unclear assent, a decline or an unattended session,
change nothing and give the manual route plus the
[CLI documentation](https://aka.ms/ft-cli/start). Manual completion returns to
[readiness](#readiness); [sign-in](cli-install.md#sign-in) has its own choices.
