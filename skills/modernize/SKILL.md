---
name: modernize
description: 'Bring an old PR up to date with the default branch, and decide whether it should still exist. Use when asked to rebase a PR or "modernize".'
---

# Modernize

Bring the idea up to date, not only the branch. A clean rebase does not show the PR still belongs.

## What you may do

Rebase the PR's branch in a worktree of your own. Turn auto-merge off if it is on, then push against the head from before the rebase: `git push --force-with-lease=<branch>:<old head> origin HEAD:<branch>`. You may update the PR description where it no longer holds. Nothing more: never merge, close, retarget or comment on the PR unless the user asked.

## Check what changed underneath it

Fetch the default branch and the PR's head, and note the head commit. Read the PR's goal, its review (on GitHub or in its description) and its whole diff. Then read what landed on the default branch since the PR's branch split off, and look for what a clean rebase would hide:

- Was the problem already solved, or the code replaced?
- Did APIs, types, schemas or who owns what change?
- Was the touched code deleted, moved or deliberately simplified?
- Would landing this bring back old behavior, or leave two ways to do the same thing?
- Do other open PRs change the same files?

## Choose before you push

- **Modernize:** the goal and the shape still fit. Rebase onto the fetched default branch. Resolve conflicts so they keep both the PR's intent and the newer code's rules; if a conflict shows the designs clash, choose again. Compare the PR's commits before and after with `git range-diff <old base>..<old head> origin/<default>..HEAD`, read the final diff, and run the project's checks. Use the head that passed review as the old head if the branch moved since. If `range-diff` shows the PR's own lines unchanged (only context moved), its review still stands; otherwise rerun review on the difference. Either way, rerun the verification checks that the PR's changes or what landed underneath them could affect. Then push.
- **Rework:** the goal still holds, but a plain rebase would keep a design that no longer fits. Describe the smallest rewrite that would work, and stop before pushing unless the user asked for the rework. A rework the user asks for goes through `full-stop` like any change.
- **Close:** it is superseded, obsolete, or not worth what is left to do. Give the evidence and stop. Close it only if the user said you may, as `catch-up` does.

## Report

Start with **Modernize**, **Rework** or **Close** and the reason. Then: the PR link, what changed on the default branch that matters to it, whether the rebase and push and checks passed, and any decision left for the user or anything not verified.
