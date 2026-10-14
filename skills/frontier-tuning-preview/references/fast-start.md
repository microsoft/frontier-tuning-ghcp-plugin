# Get a useful first result from your ALE

Use the [shared journey](../GUIDE.md). Each recipe lives in its playbook:

| Goal | Where |
| --- | --- |
| A first evaluation | [Choose what to learn](../playbooks/evaluation.md#choose-what-to-learn) |
| Quick, or a standalone Simple trial on one request | [Quick](../playbooks/tuning-flows.md#quick-quality-checks-plus-optimized-inference) and [trial on one request](../playbooks/harness-tuning.md#native-trial-on-one-request) |
| Compare inference strategies | [Harness tuning](../playbooks/harness-tuning.md) |
| Light: improve the instructions and quality checks | [Light](../playbooks/tuning-flows.md#light-reviewed-samples-refined-instructions-harder-checks) |
| Deep: explore model fine-tuning | [Model tuning](../playbooks/model-tuning.md) |

## Choose the shortest faithful input path

| Actual need | Next action |
| --- | --- |
| Supplied facts/documents are the task input | Use them directly |
| The task requires existing tools | Read only the relevant identities, schema and access |
| A missing integration can be simulated usefully | Agree the narrower evidence and verify an available mock-tool route through the installed CLI before using it |
| An existing authorized MCP endpoint | Review its exact registration and authentication |
| A local endpoint must be reachable from cloud execution | Review supported connectivity and exposure as a material sharing choice |

Do not replace retrieval with supplied answers, silently substitute mocks,
broaden the case or assume access to missing business data. Tool-source changes
retain their actual capability/unknown-impact checks; use
[CLI contract](cli.md). They are not prerequisites to
saving an unrelated skill.
