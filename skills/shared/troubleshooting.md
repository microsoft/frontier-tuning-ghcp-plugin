# Troubleshooting

Use this when Frontier Tuning isn't working and [CLI recovery](cli.md#failures-and-recovery) doesn't explain it.

- Start from the symptom and the failed command. Use read-only checks: `--version`, `auth check`, command `--help`, job status and diagnostics. Tell apart launch, sign-in, access, service and run failures.
- If the plugin's instructions seem stale, check for duplicate or outdated plugin installations; don't remove anything automatically.
- Never open credential caches, tokens or Copilot config files.
- Propose the smallest fix, explain its effect and get approval before changing anything. Check state before repeating a write or paid run; a timeout doesn't prove the work stopped.
- If unresolved, say what failed, what you checked, what's unknown and the next step. Before sharing a support report, remove credentials, tenant details, personal IDs, home paths and private content, and let the user review it. Team help: [support](https://github.com/microsoft/frontier-tuning-ghcp-plugin/blob/main/SUPPORT.md).
