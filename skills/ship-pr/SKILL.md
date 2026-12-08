---
name: ship-pr
description: Take a change to a proven, reviewed PR that is ready to merge, and merge it only when the user passes `merge`. Use only when the user names `ship-pr`.
disable-model-invocation: true
---

# Ship PR

If the user triggered this, it's because they are not watching this thread, and
they want you to complete the work end-to-end autonomously. Your updates and
your final message go unread until long after you stop. You own the work from
its current state to a PR that is ready to merge. With the argument `merge`,
you own it to a merged PR.

If the user did not explicitly invoke `ship-pr` in some clear way, do not
assume full autonomy. If they did, everything below applies.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this document are
to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only
when, they appear in all capitals.

The user grants you permission to:

- Merge the PR once the merge gate passes, only in merge mode.
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Use the test methods that Proof needs, without asking first.

You MUST NOT approve a deployment gate or an environment review, or start a
production deploy. Ask when a merge to the default branch starts a production
deploy. A deploy changes production, and only the user accepts that risk.

## Modes

The default mode stops at "ready to merge". The argument `merge` turns on the
merge step (step 6).

The review loop in step 3 is `fable-loop` by default. The argument `carbon`
picks `carbon-loop` instead. The arguments combine, as in `ship-pr merge carbon`.

### No merging

In the default mode, you may commit, push, rebase, fix conflicts, and use
`--force-with-lease` on this task's branch. Never merge, enable auto-merge,
enter a merge queue, push to the default branch, bypass branch protection, or
delegate those actions.

Disable existing auto-merge and remove the PR from any merge queue before
work begins; check again before each push. Report these changes. If you
cannot prevent automatic merging, report the blocker before proceeding.

### Stop at the gate

In the default mode, use the merge gate as the readiness check. Replace the
merge and final report steps with a handoff. Make proof and review cover the
final diff; recheck behavior changes and meaningful conflict fixes before
handoff.

Fetch the target branch and check the live PR's head, base, checks, reviews,
and mergeability. Confirm it is open, not a draft, and not set to merge
without the user. If someone else merged it, report that instead.

- Ready to merge: the merge gate passes. Leave the PR open and unmerged.
- Waiting for required approval: only human approval remains. Confirm that
  this is the actual blocker.
- Blocked: explain what prevents readiness, what you tried, and what is
  needed. Follow "Asking the user".

In T3 Code, call `unwatch_pull_request` before the handoff or a question.
Report the PR link, final head, verdict, proof, reviewer outcome, and remaining
risks. State whether the PR is still open and unmerged.

## Models

Implementation subagents run on Claude Opus. The host evaluates their work.

## Testing permission

A `ship-pr` invocation is the permission. If a project file or other
instruction says to ask before a test method, or to leave testing to the
user, this request replaces that rule for this task.

That includes ask-first rules for computer use, browser automation,
simulators and devices, running the app or a dev server, screenshots, and
visual checks. Use the method that gives direct proof. List it in the
report.

Rules about how to test still apply. Follow rules that name the correct
command, fixture, or check. This permission only removes the ask-first or
leave-it-to-the-user step. It does not override a repo's keep bar for
permanent CI tests. If a preferred method cannot prove the change, use a
gated method under this permission.

It covers only the tests needed for this task. It does not add permission
for the steps under "Asking the user", such as production changes or data
deletion. It also does not bypass a harness or system approval prompt if
one appears.

## Steps

1. **Finish the change.** Complete the goal from the user's request with the
   smallest change that works. Fix the case that happened, not every case
   that could. If you are on the default branch, create a branch first.
2. **Prove it.** Get proof for every change you made. See "Proof".
3. **Get feedback.** Read `../fable-loop/SKILL.md` and follow it to verify
   changes. With the argument `carbon`, read `../carbon-loop/SKILL.md`
   instead.
4. **File the PR.** Rebase onto the latest default branch first. Write the PR
   with the `com` skill's PR route when it is installed, else with the `pr`
   skill. When neither is installed:
   - Follow the repo's title convention.
   - Open the description with the problem, then the solution.
   - Add a `## Verification` section that shows how you proved the change
     (`Tests kept: none` is fine when you kept no permanent test).

   Add no model or agent footer.
5. **Babysit the PR.** Read `../babysit-pr/SKILL.md` and follow it. Fix real
   findings and CI failures. Get proof for each fix before you push it.
6. **Merge** when the merge gate passes, only in merge mode. In the default
   mode, follow "Stop at the gate".
7. **Report** in your final message: the PR link, the merge commit in merge
   mode, your proof, and each decision you made for the user.

Stay active from step 1 to step 7. If you end your turn while checks or bots are
pending, the work stops, because nobody will prompt you again. Wait with the
watcher from `babysit-pr`, so something wakes you when the PR changes. In T3
Code that is `watch_pull_request`. If you stop before the merge or at the gate,
call `unwatch_pull_request` first.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Proof is not automatically a permanent CI test. A temporary test that fails
  before the fix and passes after is valid proof. Delete it before you commit.
  Commit a permanent test only when the user asked for tests. Then read
  `../testing/SKILL.md` if it is installed. Record ephemeral proof in the PR
  Verification section (`Tests kept: none` is fine).
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works. Attach screenshots to the
  PR when they help and you have a way to upload them.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Your proof covers every change in the diff.
- Required checks are green.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with the default branch, and GitHub reports it as
  mergeable.

In merge mode, merge with the method the repo uses. Check the allowed methods
and recent merged PRs. If the repo uses a merge queue or auto-merge, stay until
GitHub reports the PR as merged. Merge through branch protection as configured.
Never use `--admin` or other bypasses.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread shows that
it is waiting: `AskUserQuestion` in Claude Code, `request_user_input` in Codex,
or the question tool your harness has. Put all the context in the question:
the PR link, what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching production,
  changing things outside the repo, closing a PR, or force-pushing any other
  branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those decisions
in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.
