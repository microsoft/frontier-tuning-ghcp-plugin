---
name: frontier-tuning-deploy
description: >-
  Put a selected version into use by publishing an agent, or one of its skills,
  to Microsoft 365 Copilot, or by enabling or disabling an agent's inference
  models. Use for deploying or republishing, configuring enabled inference
  models, checking deployment status, verifying publication and troubleshooting
  deployment issues.
---

# Frontier Tuning Deploy

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), with the `view` tool before acting, including when the user
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

Commands are in [skills/shared/cli.md](../shared/cli.md) and `--help`.

## Confirm the target

Resolve the environment and the skill or model from the conversation and
current state. Publishing always uses the current saved content, not an earlier
version. For model questions, read `models list`.

## Ask, with the facts

Ask with the native choice (**Publish this version / Not now**, **Use this
model / Not now** or **Stop using this model / Not now**), even if the request
already said "go ahead". Put these facts in the question itself:

- **Scope**: the whole agent and its skills, or one skill; for a model, every
  skill response in this environment, for everyone.
- **Can't undo**: there is no unpublish. Republishing updates the same title.
- **Audience**: who can see it, and whether the tenant allows publishing, isn't
  known.
- **Open concerns**: changes since the evaluated version, quality concerns, a
  version kept against advice.
- **Cost**: not available.

Without a native choice, change nothing; show the exact command for the user
to run.

## Run and report

Run only the approved command. A publish succeeded only when it exits 0, doesn't
return `"published": false`, and returns a `titleId`; show the title ID, version
and link. `API error (501)` means the tenant doesn't allow publishing. After a
model change, read `models list` once and report the enabled set. Switching
models is two approved steps: enable the new model, then disable the old one.

Published isn't proof that people can find it: say what's confirmed and
suggest checking in Microsoft 365 Copilot. Never retry a failed or unknown
publish or model change by yourself.
