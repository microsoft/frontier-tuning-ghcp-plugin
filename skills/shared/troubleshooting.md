# Troubleshooting

Troubleshooting finds what stops Frontier Tuning Preview from working on
this computer and helps the person fix it. It starts from the symptom, checks
what fits among the installed plugin, the Copilot host and the Frontier Tuning
CLI, offers each fix for approval and stops once the problem is fixed. When it
can't be fixed, it ends with a support report the person can share with the
Frontier Tuning team. It is the setup branch of [recovery](recovery.md).

Run it when the person says Frontier Tuning isn't working, asks to diagnose or
fix their setup, or asks for a support report, and for a failure the CLI
reference doesn't explain. Any stage can run it; it starts no stage work and
grants no approval for one. First-time readiness, a known CLI problem that
[Classify the failure](cli.md#classify-the-failure) names, such as a missing
or unsupported CLI, and signing in follow [the CLI reference](cli.md) instead,
with no troubleshooting checks or support report.

## Before the first check

Read [the checks](troubleshooting-commands.md), [the support report](support-report.md)
and [report saving](report-saving.md) in full before the first command. A fix
can update, reinstall or remove this plugin, and its files may then be
unreadable for the rest of the session.

Take the person's description of the problem from the conversation, and don't
ask for one before the checks. Note any `frontier-tuning` command that failed
earlier in this session and any ALE or job ID the person named.

## Find the cause

1. Start from the symptom: the person's words and any failed command with its
   error. Find its row in
   [Common problems](troubleshooting-commands.md#common-problems) and run only
   the [read-only checks](troubleshooting-commands.md#read-only-checks) that row
   names, one command per shell call. The other checks aren't a checklist to
   finish; skip them unless a result points to them. Checks change nothing and
   need no approval.
2. Follow what the results show. When a check explains the symptom, go to the
   fix and run no more checks. When the row's checks explain nothing, widen in
   this order: the checks a result points to, then the general checks for a
   vague symptom that haven't run, then other evidence that could explain it,
   such as the failing command's full error or its `--help`. Say no cause was
   found only after that. Use read-only commands only, and never open
   Copilot's `config.json`, `settings.json` or a credential file.

## Fix and confirm

1. Offer the [fix](troubleshooting-commands.md#fixes) for each cause found, in
   the reference's order, one question each. Each question states its finding
   and effect, because the host hides chat sent with a question. Use the
   choices [computer changes](cli.md#computer-changes) describes: a yes
   labelled for the action, **I'll do it myself** and **Not now**. Approval for
   one fix never covers another.
2. Run an approved fix, read its actual result, then repeat the check or the
   step that failed. When it now works, stop: say what was wrong, what fixed
   it and the next step, and run no further checks. Write a support report
   only when the person asks for one.
3. When no cause is found, a fix is declined or doesn't work, or the person
   asks for a support report, write the
   [support report](support-report.md#write-the-report), then end as
   [End the report](support-report.md#end-the-report) says.

After any question in this turn, the host hides chat, so the end is one
closing question that carries the summary, with the single choice **Done**
and free-form input left on.

Problems without a safe automatic fix get manual steps only. CLI
installation, sign-in and restart follow [CLI install](cli-install.md)
unchanged. Troubleshooting adds no other route for them.

## After a fix

Copilot loads plugin skills when a session starts, so a plugin fix can't be
confirmed in this session. Ask the person to start a new session and ask for
troubleshooting again. After a CLI installation or PATH change, follow
[Restart](cli-install.md#restart). Don't repeat checks that already passed.

## Return to the work

When troubleshooting interrupted stage work, name that work and recommend
continuing it once the setup works. Returning grants no approval; the stage's
own decisions still apply.