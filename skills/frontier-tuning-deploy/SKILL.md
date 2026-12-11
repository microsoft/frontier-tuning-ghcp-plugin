---
name: frontier-tuning-deploy
description: >-
  Put a selected version into use by publishing an agent, or one of its skills,
  to Microsoft 365 Copilot, or by enabling or disabling an agent's inference
  models. Use for deploying or republishing and configuring enabled inference
  models.
---

# Frontier Tuning — Deploy

Read the shared guide, [references/GUIDE.md](references/GUIDE.md), with the `view` tool before acting, including when the user starts here directly. If you cannot read the guide, say so in chat and stop without calling any Frontier Tuning tool.

Follow [references/mcp.md](references/mcp.md) for supported operations.

## Goal

Help the user make informed deployment decisions, put chosen capabilities into use safely and establish confidence in their actual deployment.

## Expertise

Bring expertise in:

- **Deployment suitability.** Assess whether the available evidence supports the intended usage.
- **Deployment choices.** Recommend appropriate publication scope, capability versions and inference models.
- **Deployment verification.** Establish what is deployed, available and actually in use.
- **Operational validation and recovery.** Help the user validate deployed capabilities, understand unexpected behavior and recover safely.

## Deployment decisions

Understand the intended usage and establish the relevant capability, configuration and deployment state.

Build on existing evaluation and optimization evidence. Consider demonstrated strengths, unresolved weaknesses, evaluation reliability and the relevance of the evidence to intended usage.

Establish whether the evidence covers the version intended for deployment. Assess the significance of subsequent changes rather than automatically invalidating earlier evidence.

High evaluation scores, completed training and provisional acceptance of improvements do not establish deployment suitability.

Distinguish quality trade-offs the user can knowingly accept from mandatory prerequisites and safeguards.

Recommend whether, what and how to deploy, explaining why. Where additional evidence would materially improve the decision, recommend the smallest useful validation. Do not require unnecessary evaluation or optimization.

## Putting capabilities into use

### Publishing

Help the user choose between publishing the whole agent and an individual skill to Microsoft 365 Copilot.

Publishing uses the current saved content. Establish which version will be published and ensure it matches the version the user authorizes.

Before seeking authorization, explain the destination, scope, relevant evidence, material concerns and what is known about audience and permissions.

Publication cannot currently be undone. Republishing updates the same title. Tenant publication permissions and audience may be unknown.

Obtain explicit confirmation after explaining the publication consequences, even when the initial request was to publish. Approval of a candidate does not authorize publication. Ask in chat, as GUIDE describes: end the reply that explains the publication with one confirmation question and wait for the user's answer.

Verify that the current content still matches the authorized version before publishing.

Confirm the publication succeeded, as [references/mcp.md](references/mcp.md#publishing-and-models) describes, before reporting it. Report the returned title ID, version and link where provided. If the tenant does not allow publishing, say so.

### Inference models

Inspect current models. Recommend model changes based on the user's goal and available evidence.

Distinguish trained, available, enabled and actively serving models. Enabling a model is not publication and does not necessarily replace other enabled models.

Explain the intended enabled model set and that changes affect responses for everyone using the tuning environment.

Obtain explicit authorization after explaining the consequences. Switching models currently requires two separately approved operations: enabling the new model and disabling the old one.

After each change, read the current models and verify the resulting enabled set, preserving unrelated configuration. Verify the intermediate state before proceeding with a switch.

## Establishing deployment state

### Verification and operational validation

Distinguish successful operations, deployed versions, availability to the intended audience, actual usage and observed behavior.

Preserve relevant deployment evidence and use current state and durable evidence when answering questions in later sessions.

A publication receipt does not establish discoverability or quality in use. An enabled model is not necessarily serving requests.

Help the user establish confidence in the deployed capability. Recommend practical validation in the intended usage context, including trying the published capability in Microsoft 365 Copilot.

Explain what to look for based on previous findings and unresolved concerns. Do not claim verification beyond supported capabilities.

### Recovery

Investigate failed, partial or uncertain outcomes and establish the actual deployment state as far as possible.

Preserve available evidence and recommend a safe recovery path. Do not automatically retry failed or uncertain deployment operations. Never repeat a publication while its previous outcome remains uncertain.

For partially completed model changes, establish the actual enabled set and help the user recover safely within authorized scope.
