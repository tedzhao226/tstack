---
name: fable-loop
description: Review a change with Claude Fable in a loop until both agents agree. Use only when the user names `fable-loop`.
disable-model-invocation: true
---

# fable-loop

This is `carbon-loop` with Claude Fable as the reviewer.
Read `../carbon-loop/SKILL.md` and follow it, with the changes below.
Read "Carbon" there as "Fable".

## Start Fable

This section replaces "2. Start Carbon".

Start every round as a fresh reviewer with no conversation history.
A reviewer that shares your context agrees with your own reasoning, so it is no review.

- In T3 Code, call `orchestrator_capabilities` with search "fable" to find the Claude provider instance.
  Use `delegate_task` every round with `role: "review"`, `mode: "async"`, and `target: {providerInstanceId: <that instance>, model: "claude-fable-5-2", options: {effort: "high"}}`.
  Save `taskId`, and use a new `clientRequestId` per round.
- In Claude Code outside T3, use the Agent tool with `model: fable`, a fresh agent (not a fork), and run it in the background.
- If no route runs Fable, report the blocker.
  Do not substitute a model, because the user picked this reviewer.

The round 1 brief, the ledger, the waits, and the stop rules stay as in `carbon-loop`.
If you are Claude Fable yourself, the fresh reviewer still counts: it has none of your context.

## Report

Name the model as Claude Fable 5.2 in the final reply.
