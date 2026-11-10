# Failure notes

Evaluate writes failure notes to find failure modes, and Optimize writes them
to find the cause of a failure goal. Both follow these rules.

Read each failing run's answer, its returned tool messages and each check's
reasoning from `evaluate results --samples`. Write one note per failure, in
plain words, naming the evaluation job ID and sample ID it came from, so the
Maker can check it against that run.

Keep what the run showed apart from your reading of it, because the Maker
confirms your reading, not the evidence:

- **Showed:** what the answer, a tool message or the check's reasoning
  contains. Describe it; never quote personal details. For
  [identity tools](directory-data.md), give only the tool name and call count.
- **Reading:** why you think it failed. Say when the evidence is thin or
  points two ways rather than forcing a cause.

The results hold the answer and the tool messages it returned, not the full
step list. Say so whenever a note relies on tool messages, since a missing or
silent step can't be seen there. Diagnostics may say more. When they are
unavailable, follow
[unavailable diagnostics](evidence.md#unavailable-diagnostics).
Name each check as [check identity](evidence.md#check-identity) says.
