# Frontier Tuning Preview

Version `1.0.1-preview` is a skills-only development candidate for
conversational **Setup → Baseline → Optimize → Deploy** through Frontier Tuning CLI.

Ask Copilot:

- "Help me build an agent for this workflow."
- "Improve the skill in my existing ALE."
- "Explain my last evaluation."
- "Continue where we left off."

Copilot drafts resources, runs agreed evaluations, presents actual answers
and grading, and guides your next decision. Optional recipes cover
instruction/rubric refinement, inference strategies and model fine-tuning.
Questions use the host's native choices. Before paid work, review the plan
and choose **Accept cost and run** or **Not now**; cost is not available.
Publishing has a separate choice. Chat updates show the stage, actual status
and next step.
Review and confirm the complete setup before the first baseline. Human
checkpoints between stages remain required when CLI commands are auto-approved.

## Requirements

- GitHub Copilot CLI or the GitHub Copilot app.
- The Frontier Tuning CLI 1.x, installed and signed in by you, with access to a
  Frontier Tuning environment. See the [CLI documentation](https://aka.ms/ft-cli/start).

## Install

| To | Run |
| --- | --- |
| Install from the awesome-copilot marketplace | `copilot plugin install frontier-tuning-preview@awesome-copilot` |
| Install from this repository | `copilot plugin install microsoft/frontier-tuning-ghcp-plugin` |
| Update | `copilot plugin update frontier-tuning-preview` |
| Remove | `copilot plugin uninstall frontier-tuning-preview` |

In the GitHub Copilot app, use **Customize → Plugins**. Start a new session
after installing or updating, then ask Copilot to start tuning a workflow.

## Learn more

Start with the [guide](skills/frontier-tuning-preview/GUIDE.md).
The [preview scope](skills/frontier-tuning-preview/references/preview-scope.md)
describes the delivered content and release acceptance.
Copilot checks the CLI first and, with your approval at each step, can install
it, sign you in and relay the preview terms for your acceptance.

This repository holds the released plugin; each release replaces it.
For help, see [support](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SUPPORT.md);
report security issues as described in
[security](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SECURITY.md).
Licensed under the [MIT License](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/LICENSE).
