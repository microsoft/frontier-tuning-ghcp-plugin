# Environment readiness

For a direct request to assess saved materials, proceed with the check.
For a proactive offer at the Setup handoff, ask whether the user wants an
Environment readiness check to look for immediate improvements before a
baseline. Help them decide whether to run it.

Use the CLI's Static Quality capability under `health quality`, following the
[CLI guidance, skills/shared/cli.md](../../shared/cli.md). It assesses saved
instructions, samples and quality checks.
Keep findings about saved materials distinct from unsaved drafts and pending edits.

## Account for known Contributor input

During a requested readiness check or Setup handoff, reuse
[retained task evidence](../../shared/evidence.md#retain-usable-evidence).
Distinguish a drafted request from a confirmed sent request, observed input
from reviewed input, and accepted changes from verified saves.
A saved resource is not proof of its author, Maker acceptance or testing.
Mention only outstanding input relevant to the agreed goal and what it could
change. Missing history or a silent recipient leaves the outcome unknown.

Use [contribution review](sme-contributions.md#choose-the-input) when the person
selects material or a saved resource for review. A readiness request does not
authorize background chat reads, new requests or grants. Do not run
`health quality check` to poll for replies. Pending Contributor input is not a
blanket reason to delay a baseline or unrelated work; explain any specific
dependency and let the person choose the next step under its existing approval
rules.

## Read the result

`health quality check` waits for the run and returns one report. Its `result`
band and `isReady` are as advisory as the rest of the check. A null band means
the service gave none. A null `overallScore` means nothing was scored, not zero.

Exit 1 with a report means at least one check errored. The rest of the report
is still usable. A command that fails without a report follows
[failure classification](../../shared/cli.md#classify-the-failure).
`state: NotFound` means the service found no environment or has quality scoring
turned off for it, so the check is unavailable. A run that is still going, or
`isPartial: true`, is an incomplete assessment. Follow its returned status
guidance.

Analyse the assessment data against the user's goal and prepared materials.
Reason about which findings matter for a meaningful baseline, explain why, and
suggest improvements supported by that evidence. Use the service's judgements
and severities as the basis, and add context rather than a separate
classification. A low score alone is no reason to advise against a baseline,
which may be the most useful next step. Compare findings with the
saved materials. When they disagree, such as a reported missing sample you can
read, show the evidence and treat that finding as unconfirmed.

## Present the findings

Lead with whether the saved materials support a meaningful baseline, with the
band and score beside it. Then prioritize the findings that matter most,
grouping related ones and summarizing passing checks briefly. For each finding
you highlight, name the affected skill, rubric or sample, explain its impact,
say whether it could undermine the baseline or is an optional improvement, and
suggest a next step. Name coverage the check didn't assess. Treat an incomplete
or failed run, and any errored or skipped check, as unknown rather than good.
Offer the remaining checks on request. When the result is good, say so briefly.

Make the result easy to take in at a glance. Use formatting the chat renders
well to set the overall outcome, what needs attention and what wasn't assessed
apart from what passed. Keep each status clear from the words alone.

## Choose the next step

The check is advisory, including findings the service labels blocking.
Recommend the most useful next step from the evidence, such as fixing what
could undermine the baseline, or going ahead with a baseline and noting the
remaining recommendations. Let the user choose, then help them with that step.
