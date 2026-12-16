---
name: sol-loop
description: 'Review gate for a change that is not significant: one GPT 6.1 Sol reviewer, read-only, at most 5 rounds.'
---

# sol-loop

The default review gate: one reviewer, not you, reads the change and says approve or what to change. It never edits. You answer its findings and ask again only if something real is open. Review is where most of a run's time goes, so keep it short.

A significant change takes the `council` skill instead.

## Before round 1

- Run the checks and fix what fails. Run the `verification` skill and have its table ready. Fix known issues and answer open PR comments first, so the review reads the change you mean to ship.
- Find the base: `git fetch origin`, then `git merge-base HEAD origin/<default-branch>`. Use the same diff command every round.
- Write the intent and what is out of scope in one or two sentences each.

## The reviewer

**GPT 6.1 Sol**, high reasoning effort, in a fresh run with no history of this thread. Use 6.1 even where a 6.2 Sol is listed: the user rates 6.1 the better reviewer. If the user names another model, use theirs.

In T3, call `orchestrator_capabilities` for the model's ID, then `delegate_task` (`role: "review"`, `mode: "async"`). Elsewhere, use your harness's subagent tool if it can run this model. Wait for the harness to tell you it has finished, rather than checking on it, with one reviewer at a time and the change left as it is while it works. Only a verdict counts: a timeout, an error or no reply is not an approval.

**Stand-in.** The reviewer is down if it cannot start, or if it fails, ends without a verdict or goes 30 minutes without answering, twice. Cancel it and send the same brief to a stand-in in a fresh run that is not you: the latest Claude flagship, or GPT 6.1 Sol when the reviewer that is down is a Claude. The stand-in's verdict counts as the reviewer's would, so a full send still merges. Name it in the PR, with the reason. If the stand-in is down too, that is a blocker for the user.

## Round 1 brief

The reviewer gets no history, so the brief carries everything:

```
Review only. Do not edit, commit, push, comment on PRs, or start other agents.

Repo: <absolute path>   Base: <sha>
Intent: <intent>
Out of scope: <scope>
How we'll know it worked: <from the plan>
Checks: <commands and results>
Verification: <the verification table; images and logs as local file paths>
Diff: git diff <base> [-- <paths>]; also read untracked files from git status --short.

Read the surrounding code. Find bugs, security holes, broken callers and
mismatches with the intent. Skip style unless it hides a bug. Flag code,
guards or tests the change does not need, and any shortcut where a sounder
way would work better for users or later changes. Ask for a permanent test
only when you can name the realistic regression the existing checks would miss.

Check the verification table against the diff. Open each piece of evidence:
does it show what its check claims, on this change? Judge it as recorded:
your own rerun passing does not make weak evidence pass. Flag evidence that does
not, any change in the diff with no evidence, and any new test that would not
catch a realistic regression the existing checks miss.

blocker = the intended case is wrong. should = a real bug users or callers
will hit, a shortcut with a clearly better way, or evidence that does not
show its check, within the intent. nit = everything else, including rare cases,
other paths and small costs.

Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Proof: <what you ran or saw>. Fix: <suggestion>
(keep ids stable across rounds)

Builder's notes: <your summary of the change>
```

## Answering findings

Check every finding and its severity yourself. Another path, a rare case, a small cost, or a request for a test that names no realistic regression is a nit, whatever its label.

- **Agree:** fix the cause, the way the code would have been written had the problem been known from the start. Prefer deleting or narrowing code over adding a lock, cache, helper or option.
- **Disagree:** say why, with evidence: `file:line`, a test, output.
- **Nit or out of scope:** decline in one line and list it as a follow-up. Never add a test for a nit.

Keep a ledger of every finding: id, outcome. After fixing, rerun the checks and the verification checks the fix touches, and `git diff --shortstat <base>`. If review fixes have made the change meaningfully bigger, stop and ask the user before doing more.

## Later rounds

5 rounds at most. Start another only if a blocker or should is open, or a fix changed behavior, including what a skill or `AGENTS.md` tells agents to do. Declined nits, nit fixes to comments, docs or formatting, and deleting or trimming low-value tests need no new round. Send a fresh reviewer the same brief plus the ledger and what changed, and ask it to look only at open ids and changed code.

## Pass, or a blocker for the user

- **Pass:** `APPROVE` on the current diff (nit fixes made after it count as reviewed), or a `CHANGES` whose findings are all nits after your own check, and no security finding open. Stop as soon as this holds.
- **Not passed after round 5:** ask the user through the question tool: each open finding with both sides in two or three lines, your recommendation first. Running out of rounds is not a pass.

Put one line in the PR description: `Reviewed with sol-loop: <N> rounds, <model that reviewed>, <result>, diff <lines before review> → <lines after>.` followed by anything declined, and each finding you graded down to a nit with your reason.
