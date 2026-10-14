# Deploy: put the chosen version to use

**Outcome:** the approved version's observed publication/model-selection
result, with remaining availability or withdrawal limits explicit.
A satisfactory baseline can enter here without fine-tuning or measured uplift.

## 1. Confirm the version and destination

Read the exact environment, selected skill/checks and relevant model catalogue.
Reconcile the retained version with current state before acting. Preserve
intervening changes for the person's decision.

Explain the supported choices in plain language:

| Intent | CLI route | Effect to explain |
| --- | --- | --- |
| Publish the environment to Microsoft 365 Copilot | `environments publish` with explicit `-e` | Publishes the environment as a declarative agent; republishing updates the existing title/version |
| Publish a selected skill | `skills publish "<SKILL_ID>"` with explicit `-e` | Publishes that skill through the supported service route |
| Change enabled inference models | `models set "<MODEL_ID>" --enabled` | Changes the environment's persistent model catalogue; enabling a model is not proof it is the only selected model |

Use the [CLI contract](../references/cli.md#adopt-and-use). Resolve only a
missing destination or version; do not ask again when already specified.
Other destinations require a supported integration rather than a guessed
publishing command.

## 2. Ask for the publication decision

Show the environment/skill name, exact retained configuration and destination.
Explain a republish or persistent model-selection effect and that cost is
not available. Use `ask_user` with **Publish this version / Not now**, or
**Use this model / Not now** for a separate persistent catalogue change.
Follow [deployment acceptance](../references/conversation.md#deployment-acceptance).

Wait for the positive selected choice. An evaluation/training acceptance is
not publication approval. If the choice tool is unavailable, keep the
configuration ready and explain that deployment is waiting for approval.
CLI 1.0.14 has no unpublish or tuned-deployment removal command; explain that
limitation before the affected operation. Deleting a training job is not
withdrawal of its model deployment.

## 3. Execute and report the observed result

Perform only the approved operation and preserve the returned identity.
For a model change, read `models list` to verify the catalogue state.
For publishing, inspect the returned title/version/link and reported outcome;
follow a returned supported status/read route when available.

Distinguish publication acknowledged, publication reported successful and
availability independently verified. A returned link alone does not establish
that people can use the agent. If no supported verification read is available,
say what was reported and that availability remains unverified.
Show a returned usable link only as provided by the service.

A failed or unknown outcome is Needs attention, not published. Reconcile
the exact target/operation before retrying; do not silently republish.
Training's `ModelDeployment` stage is not agent publication.
Finish with **Deploy · observed status**, what the person can use or must
resolve, and the exact retained configuration in supporting detail.
