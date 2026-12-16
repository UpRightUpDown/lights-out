---
name: council
description: 'Review gate for a significant change, or when the user says "council": Claude, GPT 6.1 Sol and Gemini Neon review read-only, scored out of 10, at most 5 rounds.'
---

# Council

The review gate for a significant change, and for any change when the user asks. Every other change takes `sol-loop`, which is faster and cheaper.

It works as [sol-loop](../sol-loop/SKILL.md) does, with three reviewers in place of one. Read that skill and follow all of it. What differs:

## Before round 1

If the change touches code, run the `security` skill. Each finding it keeps goes into the ledger as a blocker.

## The members

- **Claude**: the latest Claude flagship, in a fresh run that is not you.
- **GPT**: GPT 6.1 Sol, not 6.2.
- **Gemini**: Gemini Neon, through Antigravity. It never blocks: if it cannot run, or has not answered 10 minutes after the other two, cancel it, record `none` and carry on.

All at high reasoning effort, unless the user or the project names others. Get model IDs from `orchestrator_capabilities` and start all three in parallel. Claude and GPT take sol-loop's stand-in rule, with the other one as the stand-in: a second fresh run of GPT for Claude, of Claude for GPT.

Ids in the brief start `C`, `S` and `G`. Add to sol-loop's brief:

```
Also reply SCORE: <n>/10 for the change as it stands. Do not take points off
for a missing permanent test on a narrow fix, UI polish or a rare case when
the verification table shows proof. Flag new tests that are low value or
repeat an existing one.
```

## Rounds

Check each member's findings against the code as they arrive, but edit nothing until every member has finished the round or been recorded `none`. In later rounds, ask again only the members with a blocker or should still open, or every member if a fix changed behavior. Never add tests or helpers only to clear nits or raise a score. Under "council N", a score below N counts as an open finding: in the next round, ask that member what keeps it below N, and fix what is real. If only nits are left, ask the user.

## Pass

The council passes when all of these hold: Claude and GPT, or their stand-ins, have each given a verdict on the current diff; each verdict approves it or has only nits left after your own check; Gemini has answered or been recorded `none` under its rule above; and no security finding is open. If the user said "council N", Claude's and GPT's scores must also be N/10 or more. If this does not hold after round 5, ask the user.

## Recording the verdicts

In the PR description:

```markdown
## Council

Rounds: 2 · Result: passed

| Member | Round 1 | Round 2 |
| --- | --- | --- |
| Claude | 7/10 changes | 9/10 approve |
| GPT 6.1 Sol | 8/10 changes | 10/10 approve |
| Gemini Neon | none | |

Declined: C4 (nit, rename), S2 (out of scope, follow-up)
```

If a member gives no verdict, write `none`, and say why for Gemini; if it gives a verdict with no score, write `no score`. For a stand-in, name it in the member's row and say why. Never make a verdict or a score up.
