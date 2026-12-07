---
name: resume-thread
description: Get back into an old thread, recommend dropping obsolete work, or refresh it and summarize where it stands. Use only when the user names `resume-thread`.
disable-model-invocation: true
---

# Resume Thread

Get the user back into flow on an old thread with minimal cognitive load, or
clear it out if the work is no longer needed.

A `resume-thread` invocation authorizes rebasing, `--force-with-lease` on this
thread's own branch, and cleanup of task-started resources. Never merge or close
a teammate's PR. Write each GitHub comment with the `com` skill's issue-comment
route when it is installed. Add no model or agent attribution. Check the comment
for secrets before you post it.

## 1. Check if the work is still needed

Fetch latest `origin` and verify against live GitHub and the current default
branch:

- Was our PR already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed, or
  obsoleted by newer architecture)?
- Is a core teammate already further along (merged fix or further-along open
  PR)?
- Is it still significant enough to deserve the user's attention?

Recommend **DROP** only when the evidence is clear. Choose **CONTINUE** when
the work is still needed or when dropping is a borderline call.

## 2A. DROP — ask, close, notify, clean up, settle

DROP is a recommendation. Show the evidence. Then ask with the harness's
question tool before you close a PR or issue, or comment on a teammate's PR.
Continue with the steps below only for what the user approves.

1. **Close:** Close this thread's open PR(s) and obsolete issues we opened,
   with a one-line reason. If closing in favor of a teammate's *open* PR, leave
   the shared bug/feature issue open for their PR to close.
2. **Notify:** If closed in favor of a teammate's open PR, comment on their PR
   saying ours (link it) was closed in favor of theirs and asking them to let
   the user know directly if theirs won't merge.
3. **Clean up:** Stop task-started processes and resources (dev servers,
   watchers, tunnels, preview processes, temp databases/branches) strictly by
   recorded handle (task ID, PID after checking its command line, DB/branch
   name) — never by port, process name, or pattern. Leave shared data,
   unhandled items, and user-owned dirty worktree files untouched and note
   them. In T3 Code, call `unwatch_pull_request` if watching.
4. **Settle:** Settle only after the user answers. If every approved close and
   comment succeeded, call `t3_thread_organize` with `settle` as your last tool
   call when in T3 Code, then post a brief receipt. On any failure, report the blocker and leave the thread unsettled.

## 2B. CONTINUE — refresh and ELI5

1. **Refresh:**
   - Read `../refresh-pr/SKILL.md` and follow it for the PR.
   - On a `REWORK` disposition, stop before pushing and note the smallest
     credible rewrite in the ELI5.
   - With no PR yet, rebase a clean local branch onto latest base and leave
     dirty edits untouched.
2. **ELI5:** Leave the thread unsettled and summarize in plain English so the
   user can scan it in 15 seconds (no commit logs or diff play-by-play):
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** PR/issue link, what's built, rebase/rework status, and
     live CI/review state.
   - **What's left:** 1–3 bullets on actual blockers or remaining work.
   - **Next step:** one concrete action or single decision, recommendation
     first.
