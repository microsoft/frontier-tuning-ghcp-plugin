# Onboarding and environment discovery

This playbook is optional guidance. Use the shared
[guidance depth](../GUIDE.md#guidance-depth) and
[next-step contract](../GUIDE.md#next-step-contract).

**Outcome:** resolve only the missing setup or exact ALE, then continue the
person's original task. Installation presence alone is not a connection.

## Session contract

| Contract | Requirement |
| --- | --- |
| Entry | A client, account or target prerequisite is actually missing |
| Evidence | Observed setup layers and the intended exact target |
| Next decision | Resolve that gap, open the existing ALE, or create the requested new ALE |
| Exit | Continue the original work, or explain the specific remaining blocker |

A goal is enough to begin business-process discovery and drafting, once
[readiness](setup.md) has passed. Reuse known
setup; do not require an installation tutorial or full questionnaire.

For "overview", "show environments" or "show my ALEs", read one directory
page in chat using the entry skill's list procedure. Resolve a name to its
exact ID and disambiguate duplicate names.

1. Run the requested supported CLI command directly, after
   [readiness](setup.md). Use
   [CLI compatibility](../references/cli.md) for the current command contract.
   Installation, sign-in, preview terms and persistent configuration happen
   only with the person's approval, through [CLI readiness](setup.md).
2. Reuse the acting account and the exact ALE the user named or selected.
   Read that target with `environments get "<ale-id>"` and explicit `-e`.
3. When the person asks whether any ALEs exist, read a directory page before
   answering. Preserve count and continuation metadata and state its coverage.
4. Present the selected environment, current stage/status, what is ready or
   running and one recommended next step using [resumption](../references/resume.md).
   Keep exact IDs in supporting detail. Use `ask_user` choices for a missing
   new-versus-existing decision or an ambiguous target.
5. Resolve a genuine missing prerequisite through [CLI readiness](setup.md), then
   continue the original request. Keep credentials private.

The primary external reference is **https://aka.ms/ft-cli/start**.
A service-role denial needs the owner's help. Keep host permissions and
the selected account and target intact.

## Classifying a target

An existing ALE needs no local creation record or local development label.
Development/protected classification is advisory. Explain a relevant protected
target risk without turning the label into a prohibition or provider grant.
Treat any existing local labels as advisory context. New
creation has no extra development-use admission step.

## Prepare an Agent Learning Environment

If creation or preparation was requested, continue with [Creation](creation.md)
and [Preparation](preparation.md), without another "do you want to prepare?"
question. Ask only if the intended new-versus-existing target is genuinely unclear.
A native trial of an existing ALE can use one agreed request without a saved
dataset ([choose one flow](tuning-flows.md#choose-one-flow)).

Copilot supplies machine fields and drafts missing routine content. Carry the
agreed task through normal host/service permissions; Routine technical steps follow the agreed task. If an evaluation's data/tool path is
missing, keep drafting and saving useful resources; discuss the
[shortest faithful input path](../references/fast-start.md) before assuming new access.
A native trial's real business effects follow
[native trial on one request](harness-tuning.md#native-trial-on-one-request).

**Return:** the useful next milestone or one plain-language blocker, not a
setup inventory or generated-ID recital.
