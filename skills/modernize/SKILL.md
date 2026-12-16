---
name: modernize
description: 'Bring an old PR up to date with the default branch, and decide whether it should still exist. Use when asked to rebase a PR or "modernize".'
---

# Modernize

Bring the idea up to date, not only the branch. A clean rebase does not show the PR still belongs.

## What you may do

Rebase the PR's branch and push it with `--force-with-lease` against the head commit from before the rebase. Nothing more: never merge, close, retarget or comment on the PR unless the user asked. Work in a separate worktree if the current checkout has uncommitted changes or another thread is using it.

## Check what changed underneath it

Fetch the default branch and the PR's head, and note the head commit. Read the PR's goal, its review and its whole diff. Then read what landed on the default branch since the PR's branch split off, and look for what a clean rebase would hide:

- Was the problem already solved, or the code replaced?
- Did APIs, types, schemas or who owns what change?
- Was the touched code deleted, moved or deliberately simplified?
- Would landing this bring back old behavior, or leave two ways to do the same thing?

## Choose before you push

- **Modernize:** the goal and the shape still fit. Rebase onto the fetched default branch. Resolve conflicts so they keep both the PR's intent and the newer code's rules; if a conflict shows the designs clash, choose again. Compare the old and new commits with `git range-diff`, read the final diff, run the checks for the area it touches, and rerun the verification checks the rebase could have changed. Then push.
- **Rework:** the goal still holds, but a plain rebase would keep a design that no longer fits. Describe the smallest rewrite that would work, and stop before pushing unless the user asked for the rework.
- **Close:** it is superseded, obsolete, or not worth what is left to do. Give the evidence and stop. Close it only if the user said you may, as `catch-up` does.

## Report

Start with **Modernize**, **Rework** or **Close** and the reason. Then: the PR link, what changed on the default branch that matters to it, whether the rebase and push and checks passed, and any decision left for the user or anything not verified.
