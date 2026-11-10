# Support report

The support report is one Markdown file the person can share with the
Frontier Tuning team. It records what troubleshooting or a failed recovery
found and what changed. It may be posted in a public issue, so it holds no account, credential or ALE
content.

## Keep it safe to share

Apply these rules to everything the report quotes and to the final chat
summary. The one exception is the saved-path sentence, which keeps the full
path so the person can open the file.

| Content | Rule |
| --- | --- |
| The home folder at the start of a path | Replace with `~` |
| An email address | Replace with `<email>` |
| A GUID or long hexadecimal ID the person didn't name | Replace with `<id>` |
| ALE and job IDs the person named | Keep |
| Versions, operating system, shell, marketplace names, plugin file paths, exit codes and counts | Keep |
| The first lines of an error message | Keep, after the replacements above |
| Account names, tenant names, tokens or anything shaped like a credential | Leave out |
| Contents of configuration or credential files, and environment variables other than `COPILOT_AUTO_UPDATE` | Leave out |
| ALE names and descriptions, skill instructions, samples, prompts, answers, rubrics and grader reasoning | Leave out |
| Plugins whose names don't start with `frontier-tuning` | Leave out |

The person's own description of the problem stays in their words. List each
kind of replacement under **Redactions** so the reader knows what changed.

## Write the report

Write it when the problem remains, or when the person asks for one, after the
last fix. Save it as [report saving](report-saving.md#support-report)
describes. Use this outline, keep every heading, and write
**Not checked** with the reason for a check that didn't run.

```markdown
# Frontier Tuning Preview support report

Created <UTC time from the host check> by <troubleshooting, or recovery from a
failed operation>. Review it before you share it.

## Problem

<The person's description, or: Not described. Add a sentence before you share
this report.>

Last failed command: `<command>`, exit <code>.

> <First lines of its error>

## Summary

| Check | Result |
| --- | --- |
| Host | <OK or problem> |
| Plugin installs | <...> |
| Latest version | <...> |
| Skills with the same names | <...> |
| Payload integrity | <...> |
| Frontier Tuning CLI | <...> |
| Sign-in and service | <...> |
| Operation | <...> |

## Host

Operating system, shell, Copilot version and `COPILOT_AUTO_UPDATE`.

## Plugin installs

| Plugin | Marketplace | Version | Enabled | Running | Catalogue version |
| --- | --- | --- | --- | --- | --- |

Integrity result, with each changed, missing or extra file. Each skill folder
with a `frontier-tuning` name, marking the ones named exactly like a shipped
skill as conflicts.

## Frontier Tuning CLI

Version and support verdict, each launcher with its version, and Python
versions when they were read.

## Sign-in and service

`auth check` result, and the service read's exit status and count.

## Operation

The failed or named operation: ALE and job or operation IDs, `normalizedStatus`,
`isTerminal`, timestamps, and the number and codes of diagnostics issues. No
issue text that quotes a prompt or answer.

## Fixes

| Problem | Offered | Choice | Result |
| --- | --- | --- | --- |

## Still to check

What needs a new session, an app restart or the person's own step.

## Redactions

Each kind of replacement or omission made in this report.
```

## End the report

The end holds:

1. The problems found, the fixes chosen and their results.
2. "The support report is saved at `<full path>`. Review it before sharing." If
   it wasn't saved, say why.
3. To get help, follow [support](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SUPPORT.md)
   and attach the report. Say that a public issue is visible to anyone. Never
   open an issue or send the report yourself.
4. The next step: a new session after a plugin fix, a restart after a CLI or
   PATH change, or the interrupted stage when the setup works. After a declined
   or manual CLI installation or sign-in, give its copyable command and the
   [CLI documentation](https://aka.ms/ft-cli/start) link here too.

In a turn that asked no question, give these as the final chat reply, with
the first as a short table. When the report wasn't saved, show its content
there too.

After any question in the turn, the host hides chat. Then ask one closing
question that states all four, the first as a short list, with the single
choice **Done** and free-form input left on, so the person can ask about a
finding. That is the question
[report saving](report-saving.md#write-the-file)
requires. Ask nothing after it. When the report wasn't saved, the closing
question says so and offers to show it in the next reply.
