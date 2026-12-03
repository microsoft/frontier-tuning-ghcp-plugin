---
name: frontier-tuning-deploy
description: >-
  Put a selected version into use by publishing an agent, or one of its skills,
  to Microsoft 365 Copilot, or by enabling or disabling an agent's inference
  models. Use for deploying or republishing and configuring enabled inference
  models.
---

# Frontier Tuning — Deploy

Read the shared guide, [references/GUIDE.md](references/GUIDE.md), with the `view` tool before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without running any `frontier-tuning` command.

Follow [references/cli.md](references/cli.md) for actual supported operations.

## Goal

Help the user **put a chosen version into use safely**: publish an agent or one of its skills to Microsoft 365 Copilot, or change which inference models it uses, and confirm what actually happened.

## Typical progression (adapt to the request)

1. **Confirm the target.** Resolve the environment and the skill or model from the conversation and current state. Publishing uses the current saved content, not an earlier version. For models, read `models list`.
2. **Ask, with the facts.** Explain in chat with your recommendation, then ask for explicit approval, offering **Publish this version / Not now**, **Use this model / Not now** or **Stop using this model / Not now**, even if the request already said "go ahead"; a publish question reads "Publish the <skill or whole agent> <name> to Microsoft 365 Copilot? This can't be undone." Include the facts that matter:
   - **Scope:** the whole agent or one skill; for a model, every response in this environment, for everyone.
   - **Can't undo:** there is no unpublish; republishing updates the same title.
   - **Audience:** who can see it, and whether the tenant allows publishing, isn't known.
   - **Open concerns:** changes since the evaluated version, known quality concerns.
   - **Cost:** not available.

   Only the user's explicit yes to that question, after these facts, approves the change. A skipped, unclear or conditional answer, or a yes given earlier, doesn't, so change nothing.
3. **Run and verify.** Run only the approved command. A publish succeeded only when it exits 0, doesn't return `"published": false` and returns a `titleId`; show the title ID, version and link. `API error (501)` means the tenant doesn't allow publishing. After a model change, read `models list` once and report the enabled set. Switching models is two approved steps: enable the new model, then disable the old one.

## Judgment and completion

- Never retry a failed or unknown publish or model change by yourself; read the state and report it.
- Published isn't proof people can find it: say what's confirmed and suggest checking in Microsoft 365 Copilot.
- Finish with what changed, what's verified, and the recommended next action.