# Frontier Tuning Preview

Version `1.1.4-preview` is a development candidate. It helps you define good
agent behavior, draft instructions, examples and quality checks, understand
performance and assess whether changes help. Bring an idea to develop or an
agent you already use. You can draft in chat before creating an environment.

Ask Copilot:

- "Help me build an agent for this workflow."
- "Improve the skill in my existing ALE."
- "Explain my last evaluation."
- "Continue where we left off."

Copilot drafts resources, runs agreed evaluations, presents actual answers
and grading, and guides your next decision. Optional recipes cover
instruction and rubric refinement, inference strategies and model fine-tuning.
Questions prefer the host's native choices. Before paid work, follow
[cost acceptance](skills/shared/cost-acceptance.md), including
the typed human approval route when native choices are unavailable.
Publishing has a separate choice. Chat updates show the stage, actual status
and next step.
Setup helps you prepare what your task needs and recommends useful next
activities. You decide what to do. Required reviews and paid-work acceptance
still apply when you auto-approve CLI commands.

## Requirements

- GitHub Copilot CLI or the GitHub Copilot app.
- For service operations, the Frontier Tuning CLI 1.x, installed and signed in
  by you, with access to the target Frontier Tuning environment.
  Explanations and chat-only drafts need no Frontier Tuning account, CLI or
  environment. See the [CLI documentation](https://aka.ms/ft-cli/start).

## Install

| To | Run |
| --- | --- |
| Install from the awesome-copilot marketplace | `copilot plugin install frontier-tuning-preview@awesome-copilot` |
| Install from this repository | `copilot plugin install microsoft/frontier-tuning-ghcp-plugin` |
| Update | `copilot plugin update frontier-tuning-preview` |
| Remove | `copilot plugin uninstall frontier-tuning-preview` |

In the GitHub Copilot app, open **Customize**, then **Plugins**. Start a new session
after installing or updating, then ask Copilot to start tuning a workflow.

From `1.1.3-preview`, the plugin no longer includes the Frontier Tuning canvas
that earlier versions offered in the GitHub Copilot app. Ask Copilot in chat
for your ALE's setup and latest results.

## If something isn't working

Ask Copilot to "diagnose my Frontier Tuning setup". It checks what fits your
problem among the plugin, Copilot and the CLI, and offers each fix for your
approval. If it can't fix the problem, or you ask for one, it saves a support
report you can share with the team. If an evaluation or another operation failed or stopped,
ask Copilot what went wrong. It reads the operation's actual state before it
retries anything, and never repeats paid work without asking.

If Copilot doesn't recognise Frontier Tuning at all, troubleshooting can't run:

1. Run `copilot plugin list` and check that `frontier-tuning-preview` is listed
   and enabled. In the app, look under **Customize**, then **Plugins**.
2. Enable it with `copilot plugin enable frontier-tuning-preview`, or install it
   again with the command in the table above.
3. Start a new session.

## Learn more

Four skills cover the stages: `frontier-tuning-setup`, `frontier-tuning-evaluate`
(Evaluate), `frontier-tuning-optimize` and `frontier-tuning-deploy`. Copilot picks the
one that fits your request, so you can start at any stage. When something goes
wrong, any of them can run troubleshooting. All four follow the shared
[guide](skills/GUIDE.md).
For service work, Copilot checks the CLI first. With your approval at each step, it can install
the CLI and guide you through signing in, which you finish in your own terminal.

This repository holds the released plugin; each release replaces it.
For help, see [support](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SUPPORT.md);
report security issues as described in
[security](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SECURITY.md).
Licensed under the [MIT License](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/LICENSE).
