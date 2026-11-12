# Frontier Tuning CLI

Use `frontier-tuning --help` and `<command> --help` for syntax. This page only
covers what the help doesn't: readiness, pitfalls, and rules on cost and
evidence. [CLI documentation](https://aka.ms/ft-cli/start)

## Readiness

Run `frontier-tuning --version` once per session before other commands.
Release 1.0.17 or later is supported.

If the CLI is missing or too old, explain and ask before installing. Use only
the official installer: Windows `irm https://aka.ms/ft-cli/v1/ps1 | iex`,
macOS/Linux `curl -fsSL https://aka.ms/ft-cli/v1/sh | bash` (needs Python
3.10+). Don't install prerequisites or change PATH without separate approval.
Verify with `--version`; if the app still can't find it, suggest restarting the
app.

For sign-in, check with `frontier-tuning auth check`. If sign-in is needed, ask
the user to run `frontier-tuning auth login --interactive` themselves: they
choose the account and accept or decline the preview terms. Never run the
interactive login yourself, never pass `--accept-preview-terms` and never set
`FRONTIER_TUNING_ACCEPT_PREVIEW_TERMS`.

## Invocation

Use `frontier-tuning -o json -e "<RLE_ID>" <command>`. Don't switch accounts or
environments silently, and never print credentials.

## RLE operations

People may call an RLE an ALE. List environments with
`environments list --page-size 20 --count`. It returns the newest first, a page
at a time, under `value`, with the name in `displayName`. Names aren't unique.
To check whether a name exists before creating, you can stop at the first exact
match. To find which environment the user means, read every page; when several
could fit, ask which one and name the ones you found. Check for an existing match before `environments create`. Create with a task-local config file, so the new ID
isn't saved as the user's default environment:
`frontier-tuning -c "<NEW_TOML_PATH_IN_TASK_FOLDER>" -o json environments create --name "<NAME>" --description "<DESCRIPTION>"`.
The file need not exist; keep passing the same `-c` for that environment. Read
it back with `-e "<RLE_ID>" environments get "<RLE_ID>"`. Verify the returned
identity and resource state, and qualify fields the read-back does not expose.
A new RLE is empty: unless the user asked for that, continue in the same reply
by proposing its skill, checks and examples, as Setup describes.
To give someone Contributor access, check `environments access list` first, then grant with
`environments access grant "<UPN_OR_OBJECT_ID>" --role contributor` only after the
user approves that exact person and role, and read the access list back.
Granting a different role moves an existing member to it, so never use it to
change someone's role by accident.

## Pitfalls

- `skills create` is upsert by name: check for an existing skill with that name
  first. Pass the full instructions with `--prompt`, and read them back after
  saving. On Windows the shell can expand `%VAR%`, wildcards and special
  characters even in quotes; if the read-back differs, report it rather than
  saving altered text.
- `samples list` returns samples for every skill in the environment; filter by
  `skillId`. Use the intended `--type Evaluation` or `Training`.
- An empty rubric set clears existing rubrics. Read rubrics before editing and
  keep unrelated ones.
- Writes aren't atomic. Read back whatever you saved, and report its ID, what
  the read-back confirmed and what it couldn't, such as fields it doesn't
  return.
- A Copilot-side source isn't proof the agent can reach it at runtime; don't
  substitute pasted facts for a required tool without saying so.

## Rubrics

Read with `rubrics list --skill-id`, edit one with `rubrics update`, or several
with `rubrics upsert`. Changing a rubric changes the measurement: earlier
scores aren't comparable afterwards. Show the proposed checks and get the user's
acceptance of that wording before any `rubrics update` or `rubrics upsert`,
even when they asked for the change. Checks the user wrote themselves are
already accepted.

## Start an evaluation

```
frontier-tuning -o json -e "<RLE_ID>" evaluate start --skill-id "<SKILL_ID>" --base-model "<MODEL_ID>" --sample-id "<SAMPLE_ID>" --strategy "Simple"
```

Repeat `--sample-id` per sample. The CLI has no repeat option: submit the same
command once per agreed repeat. One approval covers them all. Several
`--base-model` values form one blended job unless `--per-model` was agreed.
Report every returned job ID. The service runs at most 5 evaluation jobs per
user at once, across all environments: if it refuses a start for that limit,
say so, report the jobs that did start and offer to start the rest later. It
isn't a failed evaluation.

Read a finished job's answers and grades with
`evaluate results "<JOB_ID>" --samples --schema samples-v1`. When any sample is
held back, never use that unscoped read: it fetches every sample, held-back
ones included. Read one development sample instead with
`evaluate sample-results "<JOB_ID>" --sample-id "<SAMPLE_ID>"`. Read a skill's
instructions and checks with `skills get "<SKILL_ID>" --show-rubrics`.

## Cost and authorization

Before any paid run, ask with **Accept cost and run / Not now**, and put in the
question the target, samples, model, repeats, number of jobs, what will
happen, and: **Cost is not available. This may incur charges.** When an earlier job of the
same skill measured every sample, put a usage estimate before that sentence:
its token counts scaled to the planned samples and jobs, labelled "estimate
from run <JOB_ID>". Without one, say there's no usage estimate and why. Run the accepted
plan once; anything materially different needs new approval. The service
reports usage (tokens), never a price: don't invent one, and don't call usage
a cost.

After starting an evaluation, follow [wait for an evaluation](#wait-for-an-evaluation).
After starting any other job (refinement, fine-tuning), report every job ID and
stop; check its status only when asked. Never sleep or loop in the foreground.

## Wait for an evaluation

Submit every `evaluate start` in the accepted plan first. Then start one waiter
per returned job, using the shell tool's asynchronous mode, attached to the
session and not detached. Copy the form for the host's shell exactly, replacing
only `<RLE_ID>` and `<JOB_ID>`. It reads `evaluate status` every 60 seconds
and prints the last status it read.

```sh
job='<JOB_ID>'; ale='<RLE_ID>'; interval=60; limit=14400; start=$(date +%s); out=''; py=''; for p in python3.14 python3.13 python3.12 python3.11 python3.10 python3 python; do command -v "$p" >/dev/null 2>&1 && { py=$p; break; }; done; while :; do reply=$(command frontier-tuning -o json -e "$ale" evaluate status "$job") || { printf '%s\n' "$out"; exit 2; }; out=$reply; state=$(printf '%s' "$out" | "$py" -c 'import json,sys;s=json.load(sys.stdin);t=s.get("isTerminal") if isinstance(s,dict) else None;print("succeeded" if t is True and s.get("normalizedStatus")=="succeeded" else "terminal" if t is True else "running" if t is False else "unknown")' 2>/dev/null) || state=unknown; case $state in succeeded) printf '%s\n' "$out"; exit 0;; terminal) printf '%s\n' "$out"; exit 1;; running) ;; *) printf '%s\n' "$out"; exit 2;; esac; [ $(($(date +%s) - start)) -lt "$limit" ] || { printf '%s\n' "$out"; exit 124; }; sleep "$interval"; done
```

```powershell
$job = '<JOB_ID>'; $ale = '<RLE_ID>'; $interval = 60; $limit = 14400; $start = Get-Date; $out = ''; while ($true) { $reply = frontier-tuning -o json -e $ale evaluate status $job | Out-String; if ($LASTEXITCODE -ne 0) { $out; exit 2 }; $out = $reply; $status = try { $out | ConvertFrom-Json } catch { $null }; if ($status.isTerminal -eq $true) { $out; if ($status.normalizedStatus -eq 'succeeded') { exit 0 }; exit 1 }; if ($status.isTerminal -ne $false) { $out; exit 2 }; if (((Get-Date) - $start).TotalSeconds -ge $limit) { $out; exit 124 }; Start-Sleep -Seconds $interval }
```

| Exit | Meaning | Next |
| --- | --- | --- |
| 0 | Succeeded | Read and report the results as the owning stage says |
| 1 | Another terminal status, such as failed or cancelled | Read `evaluate diagnostics "<JOB_ID>"` once and report it; read no results; start no new run |
| 2 | Unknown status, or the status read failed | Report the printed status and job ID; read no results; claim no completion |
| 124 | Still running after 4 hours | Report that the job continues on the service; never resubmit; read it when asked |

After starting the waiters, tell the user the results will follow when the jobs
finish and end the turn. Never read or wait on a waiter's output yourself; the
host delivers it when the waiter exits. Answer a progress question with one
`evaluate status` read, and never start a second waiter for the same job.

A host without background commands has no waiter: report every job ID, tell the
user to ask for progress, and read status only when asked. After a resumed
session, or a waiter that stopped without a report, read the existing job;
never start another evaluation.

## Protected evidence and comparisons

A sample is held back (validation) only when the user's hold-back decision
or a saved record says so. With a known split, every other sample is
development, readable for diagnosis and tuning. Held-back samples stay unread
until the final check, which reports only their aggregate score and grading
counts. A baseline known to have run before any hold-back decision ran on
development samples:
read its results, and ask the hold-back question before sample-dependent
instruction changes, changes to checks, or another evaluation or tuning run.

An absent record does not establish that no samples were held back. When the
split is unknown, keep sample requests, answers and per-sample grades unread.
Continue with instructions, rubrics, aggregate job metadata, model and tool
configuration, and prepare proposals supported by that evidence. State the
limits without requiring the user to reconstruct historical decisions: never
ask them to recall or identify which samples were set aside. When the split
must be resolved, ask it in chat as a decision about what to do now, with your
recommendation, beside your proposal.
Resolve the split before sample-dependent analysis or instruction changes,
changes to checks, or any evaluation or tuning run. Approved instruction
changes based entirely on authorized, non-sample evidence may be saved while
the split remains unknown. Keep sample contents protected.

Every evaluation and tuning run submits only development sample IDs. A
held-back sample runs once, in the final check.

Only compare runs with the same samples, rubrics, repeats and settings, apart
from the one model or strategy under test. A higher score on a different
measurement isn't an improvement.

## Records and reports

Keep the user's hold-back decision in
`~/frontier-tuning-reports/evaluate-record-<RLE_ID>.json` so later sessions can
read it: `{"schema": "evaluate-record-v1", "aleId": "<RLE_ID>", "records":
[{"skillId": "<SKILL_ID>", "validationSampleIds": ["<SAMPLE_ID>"]}]}`, where an
empty list means none are held back. Write it only with approval, with the
host's file tools, and keep existing content and fields. Don't write reports or other files nobody asked for.

## Failures and recovery

Check the exit status before reading output; a failed read isn't an empty
result. For a failed evaluation, read `evaluate diagnostics` once. For an
unknown outcome, read state and never resubmit. For anything else, see
[troubleshooting](troubleshooting.md).
