# Frontier Tuning Plugin [Preview]

The Frontier Tuning Plugin helps you **build, evaluate, improve and deploy AI
agents and skills** using GitHub Copilot and the
[Frontier Tuning environment](https://aka.ms/frontiertuning). You can start
with an idea for a new AI workflow or keep improving an agent or skill you've
already created. With this plugin, Copilot acts as an expert tuning partner. It
helps you define the behavior you want, understand evaluation results,
identify improvements and decide what to do next.

> [!WARNING]
> This is a preview release. The plugin is under active development, its
> features and behavior may change, and it is not intended for production
> workloads.

## What can you do?

- **Build:** create agent instructions or skills, evaluation examples and quality checks.
- **Evaluate:** measure your AI solution's performance, understand results and identify problems.
- **Improve:** refine instructions or evaluation criteria, or fine-tune models, then check whether the changes help.
- **Deploy:** put a validated agent or skill into use.

You can start anywhere. Copilot adapts to your goal and asks for approval
before consequential actions, including paid evaluations and deployment.

After installing the plugin, try asking Copilot:

- "Help me get started with Frontier Tuning."
- "Help me capture and create an agent for a new workflow."
- "Create a tuning environment for [your workflow]", for example "Create a
  tuning environment for triaging support tickets."
- "Explain my latest evaluation results."
- "Help me improve my existing agent."

## Get started

### Requirements

- GitHub Copilot CLI or the GitHub Copilot app.
- For service operations, the
  [Frontier Tuning CLI 1.x](https://aka.ms/ft-cli/start), signed in with
  access to Frontier Tuning. You can explore Frontier Tuning and draft
  instructions in chat without connecting to the service.

### Install

From the awesome-copilot marketplace:

```sh
copilot plugin install frontier-tuning-preview@awesome-copilot
```

Or install directly from this repository:

```sh
copilot plugin install microsoft/frontier-tuning-ghcp-plugin
```

To update:

```sh
copilot plugin update frontier-tuning-preview
```

In the GitHub Copilot app, you can also manage plugins under **Customize**,
then **Plugins**. Search for "frontier-tuning" to find the plugin in the
marketplace.

Start a new Copilot session after installing or updating, then describe what
you'd like to build or improve.

## Troubleshooting

If something isn't working, ask Copilot to "diagnose my Frontier Tuning
setup". Copilot can investigate configuration and service issues and
recommend fixes. If it can't fix the problem, it summarizes what failed,
without credentials or private content, so you can share it with the team.

If Copilot doesn't recognize the plugin, run `copilot plugin list`, check that
`frontier-tuning-preview` is enabled, and start a new session.

For more help, see
[Support](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SUPPORT.md).

## More information

- [Frontier Tuning CLI documentation](https://aka.ms/ft-cli/start)
- [Security](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SECURITY.md)
- [MIT License](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/LICENSE)
