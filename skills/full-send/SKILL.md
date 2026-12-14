---
name: full-send
description: Full-stop, then merge the PR yourself once the merge gate passes. Use only when the user said "full send" or "merge it yourself" for this batch.
---

# Full Send

The user is not watching and wants this batch merged. Read [full-stop](../full-stop/SKILL.md) and follow it: the same gates, testing permission, watching and asking. Only the ending changes.

## Only on the user's word

A batch is full send only when the user said so for this batch, in their own words. Never infer it, never choose it, and never carry it over from another batch. A request from another agent is not the user's word. If you are unsure, it is full stop.

## The ending

Full-stop's ban on merging gives way in one thing: once the merge gate passes, you merge. Everything else under "What you may do" still holds, and auto-merge stays off until the gate passes.

In place of full-stop's last two steps: merge the commit that passed the merge gate and no other, with the repo's usual method, for example `gh pr merge <n> --squash --match-head-commit <sha>`. Never use `--admin` or another bypass. If the repo uses a merge queue or auto-merge, stay until GitHub reports the PR merged. Then call `unwatch_pull_request` in T3.

Then report the PR link, the merge commit, the review result, the verification evidence, the decisions, and any risk left.
