---
name: council
description: 'Review gate for a significant change, or when the user says "council": Claude, GPT 6.1 Sol and Gemini Neon review read-only, at most 3 rounds.'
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

Ids in the brief start `C`, `S` and `G`. In later rounds, ask again only the members with a blocker or should still open, or every member if a fix changed behaviour.

## Pass

The council passes when all of these hold: Claude and GPT, or their stand-ins, have each given a verdict on the current diff; each verdict approves it or has only nits left after your own check; Gemini has answered or been recorded `none` under its rule above; and no security finding is open. If this does not hold after round 3, ask the user.

## Recording the verdicts

In the PR description:

```markdown
## Council

Rounds: 2 · Result: passed

| Member | Round 1 | Round 2 |
| --- | --- | --- |
| Claude | changes | approve |
| GPT 6.1 Sol | changes | approve |
| Gemini Neon | none | |

Declined: C4 (nit, rename), S2 (out of scope, follow-up)
```

If a member gives no verdict, write `none`, and say why for Gemini. For a stand-in, name it in the member's row and say why. Never make a verdict up.
