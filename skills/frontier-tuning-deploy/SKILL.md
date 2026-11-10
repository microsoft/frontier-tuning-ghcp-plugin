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

Read the shared guide, [skills/GUIDE.md](../GUIDE.md), before acting, including when the person
starts here directly. If you cannot read the guide, say so in chat and stop
without running any `frontier-tuning` command.

This skill owns the **Deploy** stage, which publishes the agent or a skill to
Microsoft 365 Copilot or changes the agent's enabled models. It ends with an
approved operation and the outcome the service reports, with what remains
unverified.

Follow [Deploy](references/deploy.md).

## Hand off

Reuse the version, environment and decisions carried in from earlier stages,
as the guide lists under [Move between stages, skills/GUIDE.md](../GUIDE.md#move-between-stages).
When the person wants different content before deploying, continue with the
stage skill that owns that change.
