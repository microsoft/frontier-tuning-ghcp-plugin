# Frontier Tuning canvas

The `frontier-tuning` canvas shows the user the tuning environment chat is
working on, its setup and its tuning progress, beside the chat. It is
optional: every Frontier Tuning capability works without it, and the
capability skills keep the workflow, its approvals and
[safeguards](frontier-tuning-setup/references/GUIDE.md#safeguards). You can't change
anything through it; only the user can save a skill's instructions there.
Each action's description and input schema say how to call it; the `guide`
action returns this guide. Links to `GUIDE.md` and `mcp.md` mean the
capability skills' files; read them through a loaded skill.

## When to use it

- **Opening.** Open the canvas when the user asks, or on your own when seeing
  the detail helps their goal, such as resuming work, reviewing a skill or
  results, or judging tuning progress. Leave it closed for questions chat
  answers fully. `closedByUser: true` means the user closed it: keep it closed
  for this conversation until they ask. Check for an open panel with
  `selection` and reuse it; call every action through `invoke_canvas_action`
  on the owning instance.
- **Staying in step.** While a panel is open, keep it on what chat is working
  on, once per need and without interrupting what the user is inspecting:
  refresh in place rather than navigate. `show` the environment, skill or run
  chat moves to. The panel reads the shown environment again by itself after
  a Frontier Tuning tool changes it. After any other change to what it shows,
  `show` again, after `report-change` for a setup change.
  Use `welcome` for a new goal, an unresolved target or after deleting the
  shown environment.
- **Pointing at detail.** To show one skill, criterion, sample or run, use
  `inspect` or `focus-reference`. For a readiness check, `inspect` `readiness`
  with the `id` that `CreateQualityEvaluation` returned; Setup opens its detail.
- **Recording what chat did.** Use `creation` while the user creates a tuning
  environment and a panel is open, and keep that view while they continue it.
  Use `publication` after a publication you verified, as their descriptions
  say.
- **No canvas.** When the host can't open it, continue in chat.

## Rules

- **Chat keeps the interpretation.** Explain results, recommend and ask for
  decisions in chat, whether or not the canvas is open. Summarize what it
  shows rather than repeat it, and never wait on or poll for it.
- **You get only what hold-back permits.** The canvas is for the user to look
  at, not a way for you to read samples. Its replies carry only evidence
  permitted for you: IDs, counts, statuses and chat-safe scores; a readiness
  reply carries only its status. What the user sees there never makes it
  readable to you; read only what a capability skill authorizes. Treat unknown
  classification as protected, not as held back, and incomplete evidence as
  incomplete; follow hold-back when using evaluation scores. When the
  user wants to see samples, `show` the setup. Never retrieve protected
  samples through chat to show them, and never ask which samples are held
  back, or for development material, just so the canvas can show something.
- **Exact IDs only.** Resolve tuning environment and skill IDs as
  [tuning environment operations](frontier-tuning-setup/references/mcp.md#tuning-environments) say.
  Never guess one or restore one from earlier, unrelated activity.
- **What it shows isn't a conclusion.** Configured models and tools aren't
  proof of runtime capability, and a plotted score series isn't an
  improvement trend.

## Sign-in and failures

- The canvas signs in through the same platform broker sign-in as chat's
  Frontier Tuning tools, and chat's tool calls reach it only through actions.
  When an action fails with `SIGN_IN_REQUIRED`, or after the `discussion`
  steps of a **Sign in through chat** hand-off, call `frontier_tuning_sign_in`.
  The user completes sign-in; you never do.
- After `BUSY`, you may call the action once more after your next step. Retry
  nothing else automatically, and tell the user what the canvas couldn't show.
