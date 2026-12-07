---
name: review-council
description: Get review from Claude Opus, Claude Fable, and Gemini 4 Carbon, and loop until they agree. Use only when the user names `review-council`.
disable-model-invocation: true
---

# Review Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback. The members are fixed: Claude Opus, Claude Fable with a fresh
context, and Gemini 4 Carbon. Run each member at high reasoning effort.

In T3 Code, use `delegate_task` to start one delegate per member in parallel.
Resolve the Claude provider instance with `orchestrator_capabilities`. For
Carbon, use `target: {providerInstanceId: "antigravity", model:
"gemini-4-carbon", options: {thought_level: "high"}}`.

Elsewhere, use the Agent tool with `model: opus` and with `model: fable`, each
with `effort: high`. Start Fable as a fresh agent with no conversation history.
For Carbon, write the brief to a file. Then run this from the repo root in the
background:

```bash
command agy --dangerously-skip-permissions --sandbox --mode plan --model gemini-4-carbon-high --print-timeout 900s -p "$(cat <brief>)"
```

If a member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

Put the score table in the final reply only:

```markdown
Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| Claude Fable | 8/10 | 10/10 |
| Gemini 4 Carbon | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Never add tests or extract helpers solely to satisfy
optional nits or chase a higher score once real bugs are fixed.
