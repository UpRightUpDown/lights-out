---
name: full-stop
description: Take a built batch through checks, verification and review to a PR, then stop for the user to merge it. Use when a batch is built and the user has not said full send.
---

# Full Stop

Take a batch from built to a PR that has passed every gate. Then stop and wait for the user to merge it. This is how every batch ends unless the user said "full send" for it, which is the `full-send` skill.

The user is not watching. Your updates go unread until long after you stop, so carry the batch to the end without being prompted, and reach the user only through the question tool.

If the idea is not built yet, follow the `building` skill first.

## What you may do

You may commit, push, rebase, fix conflicts, and force-push this batch's own branch with `--force-with-lease`.

You may also use any test method that verification needs, such as running the app, a browser, computer use or screenshots, without asking first. Handing over the batch is that permission, even where a project file says to ask first. Rules about *how* to test still apply, and so do approval prompts from the harness.

You never merge, enable auto-merge, join a merge queue, push to the default branch, or bypass branch protection, and you never ask another agent to. If auto-merge is already on, turn it off, and check again before each push.

You may not delete data, touch production, change things outside the repo, close a PR, or force-push any other branch. Ask instead.

## Steps

1. **Branch.** If you are on the default branch, make a branch first.
2. **Checks.** Run what the project's CI runs: types, lint, tests. Fix what fails. If the project's `AGENTS.md` does not say how to run its checks or its app, work it out, add it there, and record that as a decision.
3. **Verification.** Follow the `verification` skill. It comes before review, so the reviewer can check its evidence.
4. **Review.** Follow the `sol-loop` skill, or the `council` skill if the batch is significant, unless it is **light**: it only deletes files that nothing references, or only changes docs or code comments. Instructions agents follow, such as skills and `AGENTS.md`, are not light. For a light batch, record a decision saying why it is light, with the evidence: the search showing nothing references the deleted files, and the checks passing. When unsure, it is not light.
5. **PR.** Rebase onto the latest default branch, then open one PR for the whole batch, written with the `explaining` skill. It carries the decision log, the review result and the verification table.
6. **Watch.** In T3, call `watch_pull_request` and end your turn; T3 wakes you when checks finish, someone reviews or comments, or the branch conflicts. Elsewhere, use the harness's way to wait on the PR. Never end your turn with checks or bots pending and nothing to wake you. Judge checks on the PR's latest commit. A finding stays open across pushes until it is fixed, answered, or no longer applies to the latest commit. Fix real findings and failing checks. After any fix, rerun the checks, and rerun verification for any behavior it touched. A fix that changes behavior goes back to review if rounds remain; otherwise it is a blocker for the user. If fixes start making the PR meaningfully bigger, stop and ask the user.
7. **Merge gate.** T3 wakes you when the branch conflicts, not when it falls behind, so `git fetch` first and rebase if the default branch moved. A rebase keeps the review when `git range-diff` against the reviewed head shows the PR's own lines unchanged (only context moved). Rerun the verification checks that what landed on the default branch could affect. On the PR's latest commit, all of these hold:
   - the PR is not a draft and its title has no `WIP:`;
   - required checks are green;
   - review passed on this diff, or the batch is light and its decision log says why;
   - verification evidence covers every change in the diff;
   - every bot finding is fixed or answered with a reason;
   - no person is still asking for changes;
   - the branch is up to date with the default branch, and GitHub says it can merge.
8. **Stop.** Leave the PR open and unmerged. Call `unwatch_pull_request` in T3, so the thread returns to the user's inbox.
9. **Report.** The PR link, its head commit, that it is open, the review result, the verification evidence, the decisions, and any risk left.

## When the user pushes back

If the PR is open and the user pushes back in any way (disagrees, asks for a change, questions the diff), mark it work in progress before you look into it or edit anything:

1. If the PR is already merged or closed, stop and tell the user.
2. Turn it back into a draft (`gh pr ready --undo`), start its title with `WIP: `, and check auto-merge is off.
3. Keep it a draft while you work, and when you hand it back unresolved. Once it is resolved (pushed, or settled with no change), rerun the gates any change touches, take `WIP: ` off the title, mark it ready (`gh pr ready`), and carry on from step 6.

## Asking the user

Ask only when you cannot go on alone:

- you cannot verify a change;
- review did not pass by its last round;
- review fixes are making the PR meaningfully bigger;
- the merge gate cannot pass and you cannot fix it;
- the next step is outside what you may do above;
- the idea is unclear in a way that changes the result;
- another PR makes this one pointless.

Decide everything else yourself and record it as a decision. If there is no question tool, or it returns no answer, leave the PR open and unmerged and start your final message with the question.
