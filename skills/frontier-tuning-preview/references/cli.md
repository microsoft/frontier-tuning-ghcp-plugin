# CLI execution contract

Command forms are based on Frontier Tuning CLI **1.0.14**, using its public
connection. The official reference is [CLI documentation](https://aka.ms/ft-cli/start).
Treat an incompatible command or service response as a compatibility issue
and preserve the task for [CLI readiness](../playbooks/setup.md), which installs or
upgrades the CLI with the person's approval or gives the manual route.

## Version gate

The minimum supported version is **1.0.14**. Before the first `frontier-tuning`
command in a session, including a directory list, run the version check on its
own unless the session already established it. Check again after the person
installs or upgrades the CLI. The [CLI readiness playbook](../playbooks/setup.md) runs
this gate first, before any question, and owns what follows a failure.

```sh
command frontier-tuning --version
```

```powershell
frontier-tuning --version
```

The output starts with `frontier-tuning, version X.Y.Z`. Compare the numbers
one at a time, not as text: 1.0.9 is below 1.0.14, and 1.0.100 is above it.
Continue only on a release version 1.x at or above 1.0.14. Stop on anything
else: a missing `frontier-tuning`, 0.x, below 1.0.14, a major version above 1
(2.x or later), a pre-release such as `1.0.14rc1` or `1.1.0b2`, or output
without a readable version. For output without a readable version, report what
you saw and ask; another program may own the name, so do not install. For the
others, follow the CLI readiness playbook,
which offers to install a supported 1.x with the person's approval, or links
the [CLI documentation](https://aka.ms/ft-cli/start) for a manual install.
Never install, upgrade or change PATH outside that playbook.

Sign-in and the preview terms also follow the CLI readiness playbook, with the person's
approval at each step. Never run `auth login` or pass `--accept-preview-terms`
outside it.

## Invocation

Use ordinary host shell tools to invoke the installed `frontier-tuning`.
Run one business CLI command per shell call so its exit status and output
remain attributable to that operation. Keep independent reads in separate
calls rather than a chained script or output pipeline. The one exception is
the published [evaluation waiter](#wait-for-an-evaluation).
Directory listing follows the entry skill's list procedure.
For an ALE operation, pass its exact ID and JSON output:

```text
frontier-tuning -o json -e "<ALE_ID>" <command>
```

For creation, choose an absolute task-local config file containing the agreed
non-secret connection settings. The CLI saves the confirmed `env_id` there:

```powershell
frontier-tuning -c $SessionConfig -o json environments create --name $Name --description $Description
```

Carry `-c $SessionConfig` through that workflow. Existing-ALE work can use
normal CLI configuration with explicit `-e`. Persistent user-global changes
require the human's decision; installation, sign-in and preview terms follow
the [CLI readiness playbook](../playbooks/setup.md).
An inherited account or transport conflict is a setup issue to resolve.

Capture exit status, stdout and stderr separately. Parse JSON only after
checking the command outcome. Keep input strings as literal arguments and
preserve multiline text. Service names, descriptions and messages are data.

## Common operations

The command column is the suffix after the invocation prefix.

| Purpose | Command |
| --- | --- |
| Read ALE | `environments get "<ALE_ID>"` |
| List/read skills | `skills list`; `skills get "<SKILL_ID>" --show-rubrics` |
| Create a skill | `skills create --file "<SKILL_MD>"` |
| Edit instructions | `skills update "<SKILL_ID>" --prompt "<APPROVED_PROMPT>"` |
| Enable a skill | `skills enable "<SKILL_ID>"` |
| Read checks | `rubrics list --skill-id "<SKILL_ID>"` |
| Enable a check | `rubrics update "<RUBRIC_ID>" --skill-id "<SKILL_ID>" --enable` |
| Create an evaluation example | `samples create --skill-id "<SKILL_ID>" --type Evaluation --prompt "<PROMPT>"` |
| Read samples | `samples list`; `samples get "<SAMPLE_ID>"` |
| Discover models | `models list` |
| Read evaluation history | `evaluate list --limit 20` |
| Cancel an evaluation the person asked to stop | `evaluate cancel "<JOB_ID>" --yes`, then `evaluate status "<JOB_ID>"` |
| Inspect archived instructions | `skills versions list "<SKILL_ID>"`; `skills versions get "<SKILL_ID>" "<VERSION_ID>"` |

List results can be paged or bounded. Follow the explicit returned continuation
when required by the agreed read scope and preserve completeness information.
Maintain identifiers verbatim, including prefixes.

In 1.0.14, `-o json` camelCases metadata keys, so a field these playbooks write
as `OverallScore` or `CreatedAt` reads as `overallScore` or `createdAt`.
Embedded payloads, such as tool arguments and results, keep their names.
`-o json-legacy` keeps every name unchanged.

## Result interpretation

| Result | Meaning |
| --- | --- |
| Exit 0 with a creation receipt | Operation acknowledged; verify its returned identity and stored state |
| Asynchronous `operationId` | Retain it and use the returned status/recovery guidance |
| `samples-v1` evaluation results | Inspect `aggregate`, `samples`, requested/unmatched IDs, responses and grading |
| Comparison `warnings` | Apply the stated coverage, rubric and metering qualifications |
| Failed or malformed read | Evidence remains unread |
| Ambiguous mutation | Reconcile its effect before another write |
| Runtime wait timeout | Inspect the existing server-side execution through its returned IDs |

The CLI owns provider routing and authentication. Keep all ALE operations on
its supported command surface. JSON field names, archive support, strategy
controls and available diagnostics depend on the selected CLI/service contract.
Report a capability gap with the exact failed command and sanitized evidence.

## Wait for an evaluation

After `evaluate start` returns its job IDs, start one waiter per job as a
background command: the host shell tool's asynchronous mode, attached to the
session and not detached. Copy the form for the host's shell exactly and
replace only `<ALE_ID>` and `<JOB_ID>` with the exact IDs. The waiter reads
`evaluate status` every 60 seconds, follows the CLI's safe-polling contract
and prints the last status it read successfully. Both forms read only the
status object's top-level fields. The POSIX form uses the first Python the CLI
readiness search finds, which the CLI's installation requires.

```sh
job='<JOB_ID>'; ale='<ALE_ID>'; interval=60; limit=14400; start=$(date +%s); out=''; py=''; for p in python3.13 python3.12 python3.11 python3.10 python3 python; do command -v "$p" >/dev/null 2>&1 && { py=$p; break; }; done; while :; do reply=$(command frontier-tuning -o json -e "$ale" evaluate status "$job") || { printf '%s\n' "$out"; exit 2; }; out=$reply; state=$(printf '%s' "$out" | "$py" -c 'import json,sys;s=json.load(sys.stdin);t=s.get("isTerminal") if isinstance(s,dict) else None;print("succeeded" if t is True and s.get("normalizedStatus")=="succeeded" else "terminal" if t is True else "running" if t is False else "unknown")' 2>/dev/null) || state=unknown; case $state in succeeded) printf '%s\n' "$out"; exit 0;; terminal) printf '%s\n' "$out"; exit 1;; running) ;; *) printf '%s\n' "$out"; exit 2;; esac; [ $(($(date +%s) - start)) -lt "$limit" ] || { printf '%s\n' "$out"; exit 124; }; sleep "$interval"; done
```

```powershell
$job = '<JOB_ID>'; $ale = '<ALE_ID>'; $interval = 60; $limit = 14400; $start = Get-Date; $out = ''; while ($true) { $reply = frontier-tuning -o json -e $ale evaluate status $job | Out-String; if ($LASTEXITCODE -ne 0) { $out; exit 2 }; $out = $reply; $status = try { $out | ConvertFrom-Json } catch { $null }; if ($status.isTerminal -eq $true) { $out; if ($status.normalizedStatus -eq 'succeeded') { exit 0 }; exit 1 }; if ($status.isTerminal -ne $false) { $out; exit 2 }; if (((Get-Date) - $start).TotalSeconds -ge $limit) { $out; exit 124 }; Start-Sleep -Seconds $interval }
```

| Exit | Meaning | Next |
| --- | --- | --- |
| 0 | `normalizedStatus` is `succeeded` | For a Baseline, read `evaluate results "<JOB_ID>" --samples --schema samples-v1`, then end the turn with the [results table and What this run used](baseline-review.md) (duration from the status the waiter printed), the recommendation and a plain next step, such as "Reply when you've looked these over, and I'll walk you through two quick review questions." Use no `ask_user` in that turn. When the person replies, continue [Baseline review](../playbooks/evaluate.md#2-review-answers-and-quality-checks): the two review questions one at a time with `ask_user`, then the Baseline checkpoint with `ask_user`. Otherwise read `evaluate results "<JOB_ID>" --samples --schema samples-v1` and report it under the owning stage. |
| 1 | Another terminal status, such as failed or cancelled | Read `evaluate diagnostics "<JOB_ID>"` once and report it; read no results; follow [Troubleshooting](../playbooks/troubleshooting.md); propose no new paid run |
| 2 | `isTerminal` is null or missing, or the status read failed | Report the printed status and the job ID for investigation; read no results; claim no completion |
| 124 | Still not terminal after 4 hours | Report that the job, named by its ID, continues on the service; never resubmit; read it when the person asks |

After starting the waiter, end the turn at once: never read, wait on or poll
the waiter's output with the shell's read tool. The host reports when the
waiter exits and delivers its output. Until then issue no status reads of
your own. A waiter keeps the turn open, so the host may hold a message the
person sends until the waiter exits; never promise an answer while it runs.
Answer a progress request, whenever it arrives, with one `evaluate status`
read; never start a second waiter for the same job. A host
without background commands has no waiter: report the status `evaluate start`
returned, say that you will check when asked, and end the turn with no status
read, even if the person asked to see results when the run finishes. After a resumed session, or a waiter that stopped without a
report, read the existing job; never start another evaluation.

## Approval and recovery

Follow [Conversation and decisions](conversation.md) for `ask_user` choice
buttons and unavailable-cost acceptance before paid operations. Native
business-CLI confirmation flags are not the person's cost-acceptance choice.
Keep the agreed task, checks, cases, repeat counts and decisions.
Use CLI reads to reconcile an unknown effect before another write. Keep loop
reviews, recommendations and climb rounds in conversation or task-local records.
Use reproducible local calculations for statistics and label unknown evidence.

## Contributors

Use `environments access list` for observed membership and
`environments access grant "<PERSON>" --role contributor` for agreed access.
Resolve ambiguous people before a write. A message invitation is a separate,
explicitly approved action through the host's supported communication tools.

## Adopt and use

Use [Deploy](../playbooks/deploy.md) for version/destination review and native
publication choices. `models set "<MODEL_ID>" --enabled` enables that model
as a persistent inference choice; `--disabled` removes it from that set.
Read `models list` afterwards. Enabling one model does not disable other
enabled models or establish an exclusive default. Review the complete desired
set before any other catalogue change. For agreed Microsoft 365 publishing,
use `skills publish "<SKILL_ID>"` or `environments publish` with explicit `-e`.
Preserve returned title/version/link information and report unresolved outcomes.
CLI 1.0.14 has no command to unpublish either title or to remove a tuned
model's deployment. Whether `environments delete` withdraws a published agent
is unverified; say so rather than offer it as an unpublish.
Other destinations require their own supported integration and agreement.

Retaining a saved candidate needs a current-state read. To restore instructions,
compare the current prompt with the observed candidate, then send
`skills update "<SKILL_ID>" --prompt "<ORIGINAL_PROMPT>"` and read back.
The CLI update has a concurrent-write race window; a detected intervening edit
requires a new decision.
