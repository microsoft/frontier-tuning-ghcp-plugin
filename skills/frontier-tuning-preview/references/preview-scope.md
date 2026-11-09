# Preview scope

Frontier Tuning Preview delivers one product skill, a guide, phase/technical
playbooks and their references as static Markdown and JSON.

| Journey | Delivered guidance |
| --- | --- |
| Setup | Create or reuse an ALE; prepare instructions, quality checks and examples |
| Baseline | Accept the scoped evaluation and review actual answers and grading |
| Optimize | Choose a change, compare its effect and decide what to retain |
| Deploy | Approve a supported publication or persistent model change and inspect its outcome |
| Advanced requests | Quick/Light/Deep recipes, model fine-tuning and bounded hill climbing |
| Resume | Recover exact resources, runs and outstanding decisions |

The skill invokes the installed `frontier-tuning` CLI through host shell tools.
The [CLI contract](cli.md) describes the source-reviewed command baseline and
its version gate: CLI 1.x, at or above 1.0.14.
Before any question, the skill checks that the CLI is supported and signed in.
With the person's approval at each step, it can install the CLI, sign them in
and relay the preview terms for their acceptance ([CLI readiness](../playbooks/setup.md)).
Directory listing runs after that check, then the entry skill's one-page procedure.
Scope questions are answered directly from this package.

The [guide](../GUIDE.md) and [conversation contract](conversation.md) keep
resources, stage/status and the next decision visible in plain-language chat.
The host's `ask_user` choices collect acceptance of unavailable costs and
separate deployment decisions; without that interface those operations wait.
Explicit identifiers stay in supporting evidence. Host permissions and service
authorization remain attached to each actual operation.

The package is a development candidate. Release acceptance covers observed
conversational behavior, real CLI compatibility, installation/discovery, independent
upgrade/rollback, and the supported host/platform matrix. Package checks
establish content and artifact integrity; live acceptance is a separate step.
