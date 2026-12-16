---
name: explaining
description: 'Explaining a batch: its PR description, or a report on work the user did not watch ("what happened"). For one old thread, "catch me up" is the catch-up skill.'
---

# Explaining

The user reviews fewer, larger changes, so each one has to be quick to understand. Lead with what the user has to decide. Then walk them through the change in the order that makes it make sense. Everything goes through the `writing` skill.

## The PR for a batch

Open one PR per batch. Its description has these parts, in this order:

1. **What waits on you.** One sentence: "Ready for you to merge", or the one call only the user can make. If the batch is full send, say so.
2. **What and why.** Two to four sentences: what changes for the person who uses this, and why. Start from the user's own goal for the ideas in it.
3. **Pictures.** Screenshots or a recording from verification, inline, when the change is visible. A small diagram when the change is in how parts connect: at most six boxes, a few words each, drawn as a Mermaid diagram. No picture of something you did not see.
4. **Tour.** The changed code as two to eight stops, each building on the last: the data or contract first, then what implements it, then the callers or screens. Each stop has:
   - a title saying what it does (not a file name);
   - two to four sentences on before and after;
   - at most one call only the user can make (a tradeoff, a contract, a product choice, a risk), or none. Never invent one.
   Put the test that proves a stop next to it. Group the mechanical rest (lockfiles, fixtures, renames) in a last stop with what you checked. Every changed file appears in exactly one stop.
5. **Merge risk.** Can it be undone easily (a two-way door) or not (a one-way door), and what it could break, in a line or two.
6. **Decision log.** A table of each choice made without the user: the decision, the options, and why.
7. **Review.** The line from the `sol-loop` skill, or the table from the `council` skill plus security findings. For a light batch, one line saying it skipped review and why.
8. **Verification.** The table from the `verification` skill.

The reader wants the intent and the calls; the gates already checked the code.

## Reporting work the user did not watch

When the user comes back to work they did not watch and asks what happened:

- Open with one sentence naming what waits on them, or saying nothing does.
- Say what happened in under 100 words, pictures first. One short line per thing they asked for: what came of it, and whether it is done, running, failed or not checked. Leave out work that changed nothing for them.
- Then each call waiting on them, about 30 words each: the call, your pick, what it changes for them, the evidence, the risk, and the link. Never drop a call to keep it short.
- Plain words: "the tests pass", not "CI is green". Leave out hashes, paths and commands unless the user needs one to act.
