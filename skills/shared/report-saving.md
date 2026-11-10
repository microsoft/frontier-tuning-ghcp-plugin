# Save a report

A stage report is one self-contained HTML file. It holds the real answers, so it is
written outside a git working tree, and every reply that writes one says where
it is. Each stage owns its report's content and when it is written; this file
owns where it goes, its name, the git check, the opt-out and the write. The
Evaluate report is the
[full report](../frontier-tuning-evaluate/references/full-report.md). The
[support report](#support-report) is the one Markdown exception.

## Pick the file

Without a [named target](#write-to-a-named-target), run the first command for
your shell, which prints the `frontier-tuning-reports` folder in the home
folder. Then check
names with the whole second command, never another, until one prints `False`.
Name it `<prefix>-<date>_<time>.html`, with the prefix the stage's report
guidance gives, from the first job's `completedAt` in UTC, or its `createdAt` without one, from the status already read or the
waiter's last output, such as `baseline-2026-10-15_14-46.html`. Keep every
earlier report: when the name is taken, add `-2`, `-3` and so on before
`.html`, and never replace a file. The full path is in the folder the first
command prints; never write `~`.

After the person says not to save reports, pick, check, announce and write none
in this session until they ask for one.

## Commands

Put a folder or file name in these commands only when it has just letters,
digits, spaces and `.` `_` `-` `:` `/`, or `\` in PowerShell; otherwise ask for
another. The second prints any git working tree root, then `True` when the file
exists. The third creates a named folder, with any missing folders above it.

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\frontier-tuning-reports" | Select-Object -ExpandProperty FullName
```

```powershell
git -C "<FOLDER>" rev-parse --show-toplevel; Test-Path -LiteralPath "<FOLDER>\<FILE>"
```

```powershell
New-Item -ItemType Directory -Force -Path "<FOLDER>" | Select-Object -ExpandProperty FullName
```

```sh
mkdir -p "$HOME/frontier-tuning-reports" && cd "$HOME/frontier-tuning-reports" && pwd
```

```sh
git -C "<FOLDER>" rev-parse --show-toplevel; test -e "<FOLDER>/<FILE>" && echo True || echo False
```

```sh
mkdir -p "<FOLDER>" && cd "<FOLDER>" && pwd
```

## Write the file

Before each write, run the second command on the target file again, since a
folder can become a working tree between turns and the earlier check no
longer counts. With a git root, write nothing unless the person chose **Write it
there** for that target.

Create the file once. Use the host's file-creation tool: `create` when the host
offers it, otherwise `apply_patch` adding that one new file. Such a tool is
available for the prepared report folder. Do not infer that it is unavailable
from the absence of an earlier write. Only an actual failed write call means
the report was not saved. Its result confirms the write, so never open, list or
search the file afterwards.

After writing the report in a turn that never called `ask_user`, say "The full
report, with the real answers, is saved at `<full path>`." Before ending that
turn, verify the chat reply contains that exact saved-path sentence, including
"with the real answers".

After writing the report in a turn that called `ask_user` for any reason, the
host hides ordinary chat, so don't end the turn with that sentence. Ask the one
question the stage's report guidance gives after the report's write, and state
the saved path in it.

### Report not saved

A failed write leaves the results already read in the conversation. Say why
the write failed and keep the results. After the person fixes the cause or
names another folder, write again from those results. Never rerun an
evaluation or repeat a paid read to rebuild a report.

## Write to a named target

When the person names a `.html` file or a folder for a report, write there
only. Skip the first command: check names in that folder with the whole second
command, using the folder as named, and use no other command or tool, such as a
folder view, to find it. Its full path is that folder resolved from the
current folder. When the second command says it cannot change to the folder, the
folder doesn't exist yet. Then run it on each parent folder in turn, closest first,
until it no longer says that, and treat that git root as the target's. Create the
named folder, with any missing folders above it, using the third command, and
only after that check finds no git root or the person chooses **Write it there**.
After creating it, end the saved-path sentence with "in a new folder", such as
"…is saved at `<full path>`, in a new folder." In a git
working tree, ask with `ask_user`, choices **Write it there** and **Not now**,
in a question that says the file holds "the real answers" and could be
committed. That question is the only one before the write. If they choose
**Not now**, ask nothing else in that turn. If they choose **Write it there**,
write the file, then ask the stage's question as
[the write](#write-the-file) says; for Evaluate, the [full report](../frontier-tuning-evaluate/references/full-report.md)
offers only **Pause here**.

## Support report

[Troubleshooting](troubleshooting.md) that leaves a problem unresolved or is
asked for a report, and a recovery [escalation](recovery.md#escalate), each
save one Markdown [support report](support-report.md). It uses the folder, git check, opt-out,
never-replace rule and single write above, with these differences.

| Rule | Support report |
| --- | --- |
| Name | `support-<date>_<time>.md`, from the UTC time the [host check](troubleshooting-commands.md#1-host) printed, such as `support-2026-10-26_12-40.md` |
| Content | What was checked, found and fixed, with no real answers |
| Named target | A `.md` file or a folder |
| Named-target question | Says the file could be committed, without "the real answers" |
| Reply | "The support report is saved at `<full path>`. Review it before sharing." instead of the full-report sentence |
| Question after the write | In a turn that called `ask_user`, one closing question that holds the summary and the saved-path sentence, with the single choice **Done** and free-form input left on |
