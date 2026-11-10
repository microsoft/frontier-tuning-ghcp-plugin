# Deploy: put the chosen version to use

**Outcome:** the observed result of publishing the approved version or
changing the ALE's enabled models, with what is confirmed and what remains
unverified. A satisfactory baseline can enter here without fine-tuning or
measured uplift.

## Status questions

A question about which models the ALE uses, such as whether a tuned model is
live, changes nothing and needs no proposal. Read `models list` for the exact
ALE and identify the tuned row as
[fine-tuned model identity](../../frontier-tuning-optimize/references/model-tuning.md#fine-tuned-model-identity)
describes. When the person refers to a training job, also read its
`tune status` and report its `ModelDeployment` outcome. Answer from what those
reads show. When a tuned model isn't enabled, say what enabling it would
change before any offer to enable it, as the model change's **Scope** and
**Effect** lines in step 2's **Before you decide** list state it; enabling has
its own proposal and choice, as steps 1 to 3 describe.

## 1. Confirm the target

Resolve the ALE, and the saved skill or model, from the conversation, the
handoff and current state. Ask only for what is still missing or ambiguous,
such as two skills with the same name when nothing in the request tells them
apart, and offer the candidates you read, by name and ID, so the person can
pick one. Read the exact environment, the selected skill and `models list`, and
reconcile the version the person validated with current state. Keep any later
changes and let the person decide about them under **Open concerns** in step 2.

Reuse earlier evaluation evidence and decisions. Do not require another
baseline, optimization round or training job when the person accepts the
evidence they have; state any open quality concern instead.

Identify the requested intent and explain its effects in step 2's
**Before you decide** list. The
[CLI contract](../../shared/cli.md#publication-and-model-selection) gives the
commands.

| Intent | Target and precondition |
| --- | --- |
| Publish the agent | The whole ALE and each of its skills |
| Publish a tuning skill | One saved skill |
| Publish a skill's instructions only | One saved skill, only when the person asks for it and `skills publish --help` lists `--skill-only`; otherwise say this CLI can't, and offer the standard skill publish as a separate choice |
| Use or stop using a model | The model's row in `models list`, by its `Id` |

Publishing uses the current saved content, never an earlier version. When the
person asks for an earlier version, say so and let them choose: publish the
current version after reviewing the difference, or first restore the earlier
one as a separate change. Training's `ModelDeployment` stage and a fine-tuned
model's catalogue row are neither publication nor enablement. Other
destinations require a supported integration rather than a guessed command.

Change another model's row only when the person asks for it. Switching to
another model takes two writes, each with its own choice and command: enable
the new model first, then disable the old one. If the second write doesn't
happen, report the set as read back.

## 2. Ask for the decision

Follow [deployment acceptance](../../shared/conversation.md#deployment-acceptance),
even when the request itself says to go ahead, including a request that names
the ALE and model, such as "switch it on". First show the proposal, as
[proposal review](../../shared/conversation.md#review-a-proposal) describes: on
a host that hides chat from a turn that calls `ask_user`, in a turn that asks
no native question, ending by asking in plain words whether to go ahead.

Start the proposal with the exact ALE and skill or model and what will change.
Then add a short list headed **Before you decide** with one line for each
applicable item below, in this order, and keep every line even when it seems
obvious. Keep these facts in the list rather than elsewhere in the proposal.

- For a publish:
  - **Scope.** For the agent, the whole ALE as a declarative agent in
    Microsoft 365 Copilot, naming each of its skills and saying which ones the
    person's accepted evaluation or decision doesn't cover. For one skill, its
    own Microsoft 365 skill title that runs through the ALE with its tools and
    knowledge. With `--skill-only`, a separate title with the skill's
    instructions alone, which run without the ALE's tools and knowledge, so
    results can differ from evaluated runs, and which anyone who can see the
    title can read.
  - **Republishing.** For the agent or a standard skill publish, that
    publishing again updates the same title with a new version rather than
    creating another. Say "if it was published before" when that isn't known.
  - **Can't undo.** That the CLI has no unpublish command.
  - **Audience.** That who can find or use it, and whether the tenant allows
    publishing, aren't established.
  - **Cost.** That cost is not available.
- For a model change:
  - **Enabled models.** The set now and afterwards.
  - **Scope.** That the change is persistent and applies to every skill
    response in that ALE, for everyone who uses it, not only this conversation
    or one skill, and not to answers given without a skill.
  - **Effect.** When enabling, that the model doesn't become the only or
    default one, and that enabling publishes nothing and deploys no model.
    When disabling, that the model leaves the enabled set and stays deployed.
  - **Cost.** That cost is not available.
- Last, for either, when any apply:
  - **Open concerns.** Changes made after the version the person validated,
    open quality concerns, a version kept against a recommendation and
    evidence that doesn't record which version was evaluated. A version kept
    against a recommendation is never too minor to include. An unrecorded
    evaluated version alone is no reason to hold the decision.

After the person's reply, ask with `ask_user` and keep the question to the
decision and its target, offering **Publish this version / Not now** to
publish, **Use this model / Not now** to enable a model or
**Stop using this model / Not now** to disable one. A reply that agrees in chat
still needs this choice. Chat alone collects no approval. If `ask_user` is
unavailable, change nothing, say what is ready, and give the way forward: the
person approves it in a host that offers the choice, such as the GitHub
Copilot app, or runs the exact command you show.

Ask again if the ALE, content, publish mode or model changes after the choice.
On **Not now**, make no change and end the turn without another question; the
person's choice is the result. In a model switch, the earlier enable was
already shown with its result.
Deploy neither unpublishes nor removes models; the
[`models delete` row](../../shared/cli.md#publication-and-model-selection)
says what to tell the person. Deleting a training job, the skill or the
environment is not an unpublish.

## 3. Execute and report the observed result

Run only the approved command, with the exact `-e` and `-o json`, and report
what the service returned:

- Report a publish as published only when it exits 0, doesn't return
  `"published": false` and returns a `titleId`. Show the title ID, version and
  access link as returned. `skills publish` can exit 0 with
  `"published": false`; that is not a publish.
- After `models set`, read `models list` once and report the enabled set it
  shows.
- A publish `API error (501)` means the tenant doesn't allow publishing. A
  command refused before dispatch didn't run; after sign-in, follow the CLI
  reference. Classify other failures with
  [CLI failures](../../shared/cli.md#classify-the-failure), and an unknown
  outcome with [Unknown or partial outcomes](#unknown-or-partial-outcomes).

Reported publication is not verified availability. Say what is confirmed and
what remains unverified, and suggest a suitable way to check that people can
find and use the result.

Finish with the status in plain words and what the person can use, check or
must resolve, with the exact ALE, skill or model, title ID and version in supporting
detail. On a host that hides chat from a turn that calls `ask_user`, as the
Copilot app does, the result after the choice is hidden too. So end every
approved operation's turn, whatever its outcome, with one native question whose
text is one status line with those identifiers, the access link when the
service returned one and, after a reported publish, that availability isn't
verified yet. Offer the most useful next step, such as **Check it in Microsoft
365 Copilot** as the availability check or, in a model switch, reviewing the
second change, and **Pause here**.

## Unknown or partial outcomes

[Recover](../../shared/evidence.md#recover) owns reconciliation. For Deploy:

- A publish can create or update the title before a later step, such as
  access, fails. A failed or unknown publish is neither published nor proof
  that nothing changed. The CLI has no publication read, so say the outcome
  can't be established yet and name the smallest next step, such as checking
  the destination. Show the identifiers the service returned, such as a title
  ID or transaction ID, so the person or support can trace the request, in the
  closing question step 3 describes.
- Never republish or repeat a model change on your own, and never switch the
  ALE, account, mode or model to work around the failure. A republish updates
  the same title, but it needs the person's new choice.
- Don't claim the publish was or can be undone.