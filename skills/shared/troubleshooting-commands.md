# Troubleshooting commands

| Need | Section |
| --- | --- |
| Where to start for a symptom | [Common problems](#common-problems) |
| What to run and what each result means | [Read-only checks](#read-only-checks) |
| What to offer for each problem | [Fixes](#fixes) |
| Problems the person fixes themselves | [Manual steps](#manual-steps) |

Run each command you choose in its own shell call, with the form for the
host's shell. Capture the exit status, stdout and stderr separately.
Replace a placeholder only with a value from an earlier result. A path may
hold only letters, digits, spaces and `. _ - : \ /`, and a marketplace name
only letters, digits and `. _ -`. When a value holds anything else, skip that
command and say why. Outputs can hold home folder paths and other personal
data; the [support report](support-report.md#keep-it-safe-to-share) says what
may leave this session.

## Common problems

Run only the checks in the symptom's row; widen as
[troubleshooting](troubleshooting.md#find-the-cause) says.

| Symptom | Start with |
| --- | --- |
| `frontier-tuning` isn't found, won't start or reports an unexpected version | [Frontier Tuning CLI](#7-frontier-tuning-cli) |
| `frontier-tuning` commands fail, or fail with a sign-in, access or network error | [Frontier Tuning CLI](#7-frontier-tuning-cli) and [Sign-in and service](#8-sign-in-and-service). The plugin checks can't explain a failing command |
| Skills or commands are missing, out of date or behave unlike their guidance or documentation | [Frontier Tuning CLI](#7-frontier-tuning-cli), since an old CLI is a common cause, then checks 2 to 6 |
| A named evaluation failed or looks stuck | [A named job](#9-a-named-job) |
| "Check my setup", or a vague symptom | [Host](#1-host), [Plugin installs](#2-plugin-installs), [Frontier Tuning CLI](#7-frontier-tuning-cli) and [Sign-in and service](#8-sign-in-and-service). Add a plugin check only when these show a plugin problem |
| A support report | [Host](#1-host) for the report's time, then the checks its findings need |

## Read-only checks

### 1. Host

Prints the UTC time for the report name, the operating system, the shell and
the `COPILOT_AUTO_UPDATE` setting.

```powershell
"utc $((Get-Date).ToUniversalTime().ToString('yyyy-MM-dd_HH-mm'))"; "os $([System.Runtime.InteropServices.RuntimeInformation]::OSDescription) $([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture)"; "powershell $($PSVersionTable.PSVersion)"; "COPILOT_AUTO_UPDATE=$env:COPILOT_AUTO_UPDATE"
```

```sh
printf 'utc %s\nos %s\nshell %s\nCOPILOT_AUTO_UPDATE=%s\n' "$(date -u +%Y-%m-%d_%H-%M)" "$(uname -srm)" "${SHELL##*/}" "${COPILOT_AUTO_UPDATE-}"
```

Then read the Copilot CLI version.

```powershell
copilot --version
```

```sh
command copilot --version
```

When the shell can't find `copilot`, as in the GitHub Copilot app without the
CLI on PATH, skip every other `copilot` command and use the fallbacks below.

### 2. Plugin installs

```powershell
copilot plugin list --json
```

```sh
command copilot plugin list --json
```

Copilot CLI 1.0.85 or later prints a JSON array. Each `frontier-tuning-preview`
row is an install of this plugin. Its `marketplace` names where it came from,
and an empty one means a local build. Record each install's `version`,
`enabled` and marketplace. Record any other row whose name starts with
`frontier-tuning` by name, version and marketplace only; troubleshooting
doesn't check it. Leave every other plugin out.

When `copilot` is unavailable, older than 1.0.85, fails or prints something
other than that array, read the installed manifests instead. Enabled state is
then unknown.

```powershell
$root = if ($env:COPILOT_HOME) { $env:COPILOT_HOME } else { Join-Path $HOME '.copilot' }; Get-ChildItem -Path (Join-Path $root 'installed-plugins') -Filter plugin.json -Recurse -Depth 2 -Force -ErrorAction SilentlyContinue | ForEach-Object { $m = try { Get-Content -Raw -LiteralPath $_.FullName | ConvertFrom-Json } catch { $null }; if ("$($m.name)" -like 'frontier-tuning*') { '{0}  {1}  {2}' -f $m.name, $m.version, $_.DirectoryName } }
```

```sh
root="${COPILOT_HOME:-$HOME/.copilot}"; for f in "$root"/installed-plugins/*/*/plugin.json; do [ -f "$f" ] || continue; top=$(tr -d '\n' < "$f" | awk '{n=length($0);q=0;e=0;for(i=1;i<=n;i++){c=substr($0,i,1);if(q){if(e){e=0;if(c=="\"")c="\047"}else if(c=="\\")e=1;else if(c=="\"")q=0;else if(c=="{"||c=="}")c=" "}else if(c=="\"")q=1;printf "%s",c}}' | sed -e ':a' -e 's/"[^"]*" *: *{[^{}]*}/"_":0/' -e 'ta' -e 's/^[^{]*{//' -e 's/}[^}]*$//' -e 's/{[^{}]*}//g'); name=$(printf '%s' "$top" | grep -oE '"name" *: *"[^"]*"' | head -n 1 | sed 's/.*"\([^"]*\)"$/\1/'); case $name in frontier-tuning*) printf '%s  %s  %s\n' "$name" "$(printf '%s' "$top" | grep -oE '"version" *: *"[^"]*"' | head -n 1 | sed 's/.*"\([^"]*\)"$/\1/')" "$(dirname "$f")";; esac; done; true
```

The folder's parent is the marketplace, or `_direct` for a local build. Never
read `config.json` or `settings.json` in the Copilot folder; `config.json`
holds sign-in data.

The running install is `<PLUGIN_ROOT>`, the folder two levels above the
folder that holds this file. It holds `skills/` and `package-manifest.json`. Say which
install it is.

### 3. Latest version

For each marketplace install, read the version in the marketplace catalogue
Copilot keeps on this computer.

```powershell
$cache = if ($env:COPILOT_CACHE_HOME) { $env:COPILOT_CACHE_HOME } else { Join-Path $env:LOCALAPPDATA 'copilot' }; Get-ChildItem -Path (Join-Path $cache 'marketplaces') -Filter marketplace.json -Recurse -Depth 3 -Force -ErrorAction SilentlyContinue | ForEach-Object { $c = try { Get-Content -Raw -LiteralPath $_.FullName | ConvertFrom-Json } catch { $null }; foreach ($p in @($c.plugins) | Where-Object { $_.name -eq 'frontier-tuning-preview' }) { '{0}  {1}' -f $c.name, $p.version } } | Sort-Object -Unique
```

```sh
cache="${COPILOT_CACHE_HOME:-}"; [ -n "$cache" ] || if [ "$(uname -s)" = Darwin ]; then cache="$HOME/Library/Caches/copilot"; else cache="${XDG_CACHE_HOME:-$HOME/.cache}/copilot"; fi; for f in "$cache"/marketplaces/*/marketplace.json "$cache"/marketplaces/*/.[!.]*/marketplace.json "$cache"/marketplaces/*/.[!.]*/plugin/marketplace.json; do [ -f "$f" ] || continue; flat=$(tr -d '\n' < "$f" | awk '{n=length($0);q=0;e=0;for(i=1;i<=n;i++){c=substr($0,i,1);if(q){if(e){e=0;if(c=="\"")c="\047"}else if(c=="\\")e=1;else if(c=="\"")q=0;else if(c=="{"||c=="}")c=" "}else if(c=="\"")q=1;printf "%s",c}}' | sed -e ':a' -e 's/"[^"]*" *: *{[^{}]*}/"_":0/' -e 'ta'); entry=$(printf '%s' "$flat" | grep -oE '\{[^{}]*"name" *: *"frontier-tuning-preview"[^{}]*\}' | head -n 1); [ -n "$entry" ] && printf '%s  %s\n' "$(printf '%s' "$flat" | sed -e 's/^[^{]*{//' -e 's/}[^}]*$//' -e 's/{[^{}]*}//g' | grep -oE '"name" *: *"[^"]*"' | head -n 1 | sed 's/.*"\([^"]*\)"$/\1/')" "$(printf '%s' "$entry" | grep -oE '"version" *: *"[^"]*"' | head -n 1 | sed 's/.*"\([^"]*\)"$/\1/')"; done | sort -u
```

Each line names a marketplace and its catalogue version. The POSIX form blanks
braces and escaped quotes inside JSON strings first, so a description such as
`Tune {prompts}` can't hide the entry. Compare versions by
SemVer precedence, number by number, so `1.0.10-preview` is newer than
`1.0.9-preview`. A newer catalogue version means the install is behind. No
line for the install's marketplace means the latest version is unknown. The
catalogue can be older than the marketplace itself, so a matching version
doesn't prove the install is current.

When an install is behind, name the possible causes as possibilities: a
`COPILOT_AUTO_UPDATE` of `false`, `COPILOT_OFFLINE` set, a Copilot setting that
turns auto-update off, a session started in a folder Copilot doesn't trust, or
a marketplace other than `awesome-copilot`, which updates only when it opts in.
A local build has no catalogue; report it as a local build.

### 4. Duplicate installs

More than one enabled `frontier-tuning-preview` install is a problem, and so
are several installs whose enabled state is unknown. Copilot uses the skills it
finds first and gives no warning, so the person may be running an older copy.

### 5. Skills with the same names

```powershell
$root = if ($env:COPILOT_HOME) { $env:COPILOT_HOME } else { Join-Path $HOME '.copilot' }; foreach ($d in @((Join-Path $root 'skills'), (Join-Path $HOME '.agents\skills'), '.github\skills', '.agents\skills', '.claude\skills')) { Get-ChildItem -Path $d -Directory -Filter 'frontier-tuning*' -Force -ErrorAction SilentlyContinue | ForEach-Object { $_.FullName } }
```

```sh
root="${COPILOT_HOME:-$HOME/.copilot}"; for d in "$root/skills" "$HOME/.agents/skills" .github/skills .agents/skills .claude/skills; do for s in "$d"/frontier-tuning*; do [ -d "$s" ] && printf '%s\n' "$s"; done; done; true
```

Each line is a personal or project skill folder whose name starts with
`frontier-tuning`. Only a folder named exactly like a shipped skill,
`frontier-tuning-setup`, `frontier-tuning-evaluate`, `frontier-tuning-optimize`
or `frontier-tuning-deploy`, is a problem, because Copilot prefers it to the
plugin's skill of that name. List any other name in the report for information
only; it is the person's own skill and needs no change.

### 6. Payload integrity

Replace `<PLUGIN_ROOT>` with the running install's folder.

```powershell
$root = '<PLUGIN_ROOT>'; $file = Join-Path $root 'package-manifest.json'; if (-not (Test-Path -LiteralPath $file -PathType Leaf)) { 'no package-manifest.json' } else { $m = Get-Content -Raw -LiteralPath $file | ConvertFrom-Json; $sha = [Security.Cryptography.SHA256]::Create(); $listed = @{}; foreach ($f in $m.files) { $listed[$f.path] = $true; $p = Join-Path $root $f.path; if (-not (Test-Path -LiteralPath $p -PathType Leaf)) { "missing $($f.path)" } elseif (([BitConverter]::ToString($sha.ComputeHash([IO.File]::ReadAllBytes($p))) -replace '-', '').ToLowerInvariant() -ne $f.sha256) { "changed $($f.path)" } }; $full = (Get-Item -LiteralPath $root -Force).FullName.TrimEnd('\', '/'); Get-ChildItem -LiteralPath $full -Recurse -Force -Attributes ReparsePoint -ErrorAction SilentlyContinue | ForEach-Object { $r = $_.FullName.Substring($full.Length).TrimStart('\', '/').Replace('\', '/'); if ($r -eq 'skills' -or $r.StartsWith('skills/') -or @($listed.Keys | Where-Object { $_ -eq $r -or $_.StartsWith("$r/") }).Count) { "link $r" } }; $skills = Join-Path $full 'skills'; Get-ChildItem -LiteralPath $skills -Recurse -File -Force -Attributes !ReparsePoint -ErrorAction SilentlyContinue | ForEach-Object { $r = 'skills/' + $_.FullName.Substring($skills.Length).TrimStart('\', '/').Replace('\', '/'); if (-not $listed.ContainsKey($r)) { "extra $r" } }; "checked $($m.name) $($m.version) $(@($m.files).Count) files" }
```

```sh
cd "<PLUGIN_ROOT>" || exit 1; [ -f package-manifest.json ] || { echo 'no package-manifest.json'; exit 0; }; if command -v sha256sum >/dev/null 2>&1; then sum='sha256sum'; else sum='shasum -a 256'; fi; awk -F'"' '/"path":/ {p=$4} /"sha256":/ {print $4 "  " p}' package-manifest.json | $sum -c 2>&1 | grep -v ': OK$'; find . -type l | sed 's|^\./||' | while IFS= read -r f; do case $f in skills|skills/*) printf 'link %s\n' "$f";; *) grep -qF -e "\"path\": \"$f\"" -e "\"path\": \"$f/" package-manifest.json && printf 'link %s\n' "$f";; esac; done; find skills -type f | while IFS= read -r f; do grep -qF "\"path\": \"$f\"" package-manifest.json || printf 'extra %s\n' "$f"; done; printf 'checked %s files\n' "$(grep -c '"sha256":' package-manifest.json)"
```

The last line counts the files checked. Any `changed`, `missing`, `FAILED`,
`extra` or `link` line is a problem. A `link` line names a link under
`skills/`, or a link that is or contains a listed file, whatever it points to,
because the hash would follow it to files outside the package. `no package-manifest.json` means integrity is
unknown. A local build can differ from its source on purpose, so say that for
a local build. A clean result shows the installed files match the package, not
that sign-in, the service or the host works, or that a release is ready.

### 7. Frontier Tuning CLI

Run the [version check](cli.md#version-gate) and classify its
result as that reference does. Then list every launcher on PATH.

```powershell
$seen = @{}; Get-Command -All -CommandType Application frontier-tuning -ErrorAction SilentlyContinue | ForEach-Object { if (-not $seen.ContainsKey($_.Source)) { $seen[$_.Source] = $true; $_.Source } }
```

```sh
p="$PATH:"; seen=:; while [ -n "$p" ]; do d=${p%%:*}; p=${p#*:}; [ -n "$d" ] || d=.; case $seen in *":$d:"*) continue;; esac; seen="$seen$d:"; [ -f "$d/frontier-tuning" ] && [ -x "$d/frontier-tuning" ] && printf '%s\n' "$d/frontier-tuning"; done; true
```

Each launcher is listed once, even when PATH repeats its folder. The first
line is the launcher the shell runs. For each other line, read its version.

```powershell
& '<LAUNCHER>' --version
```

```sh
"<LAUNCHER>" --version
```

More than one launcher is a problem, because a later install can hide behind
an older one. When the version check found no CLI or the launch failed, also
read the Python versions the installer needs.

```powershell
Get-Command -All -CommandType Application python, python3, py -ErrorAction SilentlyContinue | ForEach-Object { '{0}  {1}' -f $_.Source, ((& $_.Source --version 2>&1) -join ' ') }
```

```sh
for p in python3 python; do command -v "$p" >/dev/null 2>&1 && printf '%s  %s\n' "$(command -v "$p")" "$("$p" --version 2>&1)"; done; true
```

### 8. Sign-in and service

Skip this check unless the version is supported. Run `auth check` once, in its
own call, as [readiness](cli.md#readiness) runs it. Troubleshooting
continues after it whatever it reports. When it passes, make one small service
read. The command keeps the environment list inside the shell: it prints only
the exit status, whether a `value` array came back and the `count`, so no ALE
name or description reaches the conversation.

```powershell
$out = frontier-tuning -o json environments list --page-size 1 --count; $code = $LASTEXITCODE; if ($code -ne 0) { "exit=$code" } else { $j = try { $out | Out-String | ConvertFrom-Json } catch { $null }; $n = $j.count; 'exit=0 value={0} count={1}' -f ($j.value -is [array]), $(if (($n -is [int] -or $n -is [long]) -and $n -ge 0) { $n } else { 'invalid' }) }
```

```sh
out=$(command frontier-tuning -o json environments list --page-size 1 --count); code=$?; if [ "$code" -ne 0 ]; then printf 'exit=%s\n' "$code"; else printf '%s' "$out" | tr -d '\n' | awk '{t=t $0}END{n=length(t);d=0;q=0;e=0;k="";s="";v="False";m="";for(i=1;i<=n;i++){c=substr(t,i,1);if(q){if(e)e=0;else if(c=="\\")e=1;else if(c=="\"")q=0;else s=s c;if(!q&&d==1)k=s;continue}if(c=="\""){q=1;s="";if(d==1&&k=="count")m="x";continue}if(c=="{"||c=="["){if(d==1&&k=="value"&&c=="[")v="True";d++;continue}if(c=="}"||c=="]"){d--;continue}if(c==","&&d==1)k="";if(d==1&&k=="count"&&c!~/[: \t\r]/)m=m c}printf "exit=0 value=%s count=%s\n",v,(m~/^[0-9]+$/?m:"invalid")}'; fi
```

`exit=0 value=True` shows that the account reaches the service. A `count` that
isn't a non-negative whole number prints as `count=invalid`, without its value. Run it as
published, never as a bare `environments list`. Any other exit prints only its
status, and the CLI's error still reaches the shell on stderr. Classify that
failure with
[the CLI reference](cli.md#classify-the-failure). A sign-in
failure leads to the sign-in fix, and any other failure is a finding. When
`auth check` or this read fails, skip check 9.

### 9. A named job

Only when the person named both the ALE and the job, read the job's status and
then its diagnostics once each.

```powershell
frontier-tuning -o json -e "<ALE_ID>" evaluate status "<JOB_ID>"
```

```sh
command frontier-tuning -o json -e "<ALE_ID>" evaluate status "<JOB_ID>"
```

```powershell
frontier-tuning -o json -e "<ALE_ID>" evaluate diagnostics "<JOB_ID>"
```

```sh
command frontier-tuning -o json -e "<ALE_ID>" evaluate diagnostics "<JOB_ID>"
```

When only the job is named, say that the report needs its ALE ID too.

## Fixes

Offer the fixes in this order, so later fixes act on the install that stays.
Ask each question as [troubleshooting](troubleshooting.md#fix-and-confirm) describes.
**I'll do it myself** gets the commands below as manual steps, and **Not now**
changes nothing. After an approved fix, run `copilot plugin list --json` again
and report the installed version it shows.

### Keep one install

For duplicate installs, ask which one should stay. Offer one choice per
enabled install, or per install when the enabled state is unknown, such as
**Keep awesome-copilot 1.0.5-preview**, with the highest version first and
`awesome-copilot` first on a tie. Then offer **I'll do it myself** and
**Not now**. Remove each other enabled marketplace install, and leave disabled
installs as they are.

```powershell
copilot plugin uninstall "frontier-tuning-preview@<MARKETPLACE>"
```

```sh
command copilot plugin uninstall "frontier-tuning-preview@<MARKETPLACE>"
```

A local build that should go gets [manual steps](#manual-steps).

### Reinstall the plugin

For an integrity problem in a marketplace install, offer **Reinstall the
plugin**. The question says that the plugin is removed first, so a failed
installation leaves no plugin until the install command succeeds. Remove it with
the command above, then install it again from the same marketplace.

```powershell
copilot plugin install "frontier-tuning-preview@<MARKETPLACE>"
```

```sh
command copilot plugin install "frontier-tuning-preview@<MARKETPLACE>"
```

When the install fails, give the person that install command as a manual step.

### Update the plugin

For a marketplace install that is behind, or whose latest version is unknown,
offer **Update the plugin**. The question says which it is. Refresh the
catalogue, then update.

```powershell
copilot plugin marketplace update "<MARKETPLACE>"
```

```sh
command copilot plugin marketplace update "<MARKETPLACE>"
```

```powershell
copilot plugin update "frontier-tuning-preview@<MARKETPLACE>"
```

```sh
command copilot plugin update "frontier-tuning-preview@<MARKETPLACE>"
```

When both commands exit 0 and the installed version is unchanged, the
marketplace has nothing newer. When either fails, report the failed fix with its
first error lines and leave the latest version unconfirmed.

### CLI and sign-in

A missing or unsupported CLI follows [installation](cli-install.md#install-the-cli),
a stale PATH [Restart](cli-install.md#restart) and a sign-in failure
[Sign in](cli-install.md#sign-in), each with its own questions.

A supported CLI can still be behind the newest 1.x release, which no check can
read. When a CLI command fails before reaching the service, or the person asks
for the newest CLI, offer **Update the CLI**. The question says the official
installer runs again and replaces the current 1.x copy. After approval, follow
[installation](cli-install.md#install-the-cli), then run the version check again and
report both versions.

## Manual steps

These problems have no automatic fix. Explain the step, and change nothing.

| Problem | Tell the person |
| --- | --- |
| A skill folder named exactly like a shipped skill, such as `frontier-tuning-setup` | Rename or remove that folder yourself, or start Copilot from another folder when it is in a project. |
| More than one `frontier-tuning` launcher | Remove the older copy with the tool that installed it, then restart the app. |
| A local build to remove, or to repair | Remove or rebuild it the way it was installed. In the GitHub Copilot app, plugins are under **Customize**, then **Plugins**. |
| No `copilot` command, or a version older than 1.0.85 | Update Copilot the way you installed it. In the app, manage plugins under **Customize**, then **Plugins**. |
| `COPILOT_AUTO_UPDATE` set to `false` | Remove that setting if you want marketplace updates at the start of each session. |
