---
name: catch-up
description: 'Catching up on an old thread: drop it if the work is no longer needed, or bring it up to date and say where it stands. Use when the user says "catch up" or "catch me up".'
---

# Catch Up

Get the user back into an old thread with as little thinking as possible, or clear it away if its work is no longer needed. The user may send this many times in one thread, and to many threads in a row. Most of the time they do not read what you do: either the thread disappears, or it comes back with a summary they can read in 15 seconds.

A "catch up" lets you close this thread's own PRs and the issues it opened, rebase its branch with `--force-with-lease`, stop what this thread started, and settle the thread. For this thread's own PRs, that overrides `full-stop`'s rule against closing a PR. It never lets you merge, and never lets you close a PR or issue the thread's messages do not show it opening.

## 1. Is the work still needed?

Fetch `origin` and check against GitHub and the current default branch, not your memory of the thread:

- Was this thread's PR already merged or closed?
- Does the problem still exist on the default branch, or did a fix, a removal or a newer design make it go away?
- Did another thread or PR get further on the same goal: a merged fix, or an open PR that does more?
- Is it still worth the user's attention?

Choose **drop** only when the evidence is clear. Choose **continue** when the work is still needed, or when dropping is a close call.

## 2a. Drop: close, clean up, settle

1. **Close.** Close this thread's open PRs and the issues it opened that no longer apply, each with a one-line reason. If you are closing in favor of another open PR, link it in the reason and leave a shared issue open for that PR to close.
2. **Clean up.** Stop what this thread started (dev servers, watchers, tunnels, previews, temporary databases and branches) only by the handle recorded when it started: task id, a PID whose command line you checked, a database or branch name. Never by port, process name or pattern. Leave shared data, anything you cannot match to a handle, and the user's uncommitted files alone, and list them. In T3, call `unwatch_pull_request` if this thread watches a PR.
3. **Settle.** If every close and cleanup worked, write a short receipt in the thread, then make your last tool call `t3_thread_organize` with `settle` (in T3). If anything failed, say what, and leave the thread unsettled.

## 2b. Continue: bring it up to date, then summarize

1. **Bring it up to date.** Follow the `modernize` skill. A catch-up already allows its rebase and push, so do not stop to ask for them. Its report goes into the summary below rather than beside it. If it chooses Close, take the drop path instead. If you pushed, watch the PR (`watch_pull_request` in T3) until its checks finish, then call `unwatch_pull_request` before you summarize, so the thread returns to the user's inbox. If the goal still holds but the code no longer fits, do not push: put the smallest rewrite that would work in the summary. With no PR yet, rebase a clean local branch onto the latest default branch and leave uncommitted edits alone.
2. **Summarize.** Leave the thread unsettled. Write it so the user can read it in 15 seconds, with no commit logs and no account of the diff:
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** the PR or issue link, what is built, whether the rebase needed conflicts resolved, and the checks and review state now (the review may be in the PR description).
   - **What's left:** one to three bullets of real blockers or remaining work.
   - **Next step:** one action or one decision, your recommendation first. Merging is an action, so just name it. A choice between options that only the user can make goes through the question tool.
