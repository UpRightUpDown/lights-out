---
name: building
description: 'Build an idea: write the plan, build the chosen way test-first with the least new code, then hand the batch to full-stop or full-send. Use when an idea is ready to build.'
---

# Building

Turn an idea into a working change: write the plan, build it test-first, then hand it to the `full-stop` skill, or `full-send` if the user said so.

## 1. Plan

Write the plan in the idea's thread before writing code. It says:

- what will change, in a few lines;
- how we'll know it worked: what the user will do and see when it works. The `verification` skill checks exactly this, so make each line something a person could try.

If the idea is significant, or you would want the user's view on the approach, stop and follow the `options` skill first. The option the user picks becomes the plan.

If the idea changes what someone sees, follow the `design` skill as well: its design section goes in the plan, and it checks the render before hand-over.

If the plan is too big to build in one go, the idea should be split. Split it into ideas that each work alone, and build them in order.

If the idea is so unclear that you cannot write "how we'll know it worked", ask the user through the question tool whether to grill it.

Everything else you decide yourself. Record each choice as a decision.

## 2. Build

Work in a worktree, on a branch of its own.

The plan settled which way to build. This step settles how the code is written: the least new code that does the whole job. It never changes the way that was chosen.

Before writing, list every place the change must reach: callers, tests, fixtures, config and exports. That is the scope, and every part of it gets finished.

For each piece, take the first of these that fully works:

1. Does it need to exist at all? Skip options, settings and flexibility nobody asked for, and say what you skipped.
2. Is it already in this codebase: a helper, component or pattern? Use it the way the code around it does.
3. Does the standard library or platform do it? Use that, unless the project has its own.
4. Does an installed dependency do it? Use it. Write a few lines rather than add a dependency.
5. Otherwise, write the least code that works. A line a reader has to decode is not short.

While writing:

- Add no abstraction, wrapper, option, config or code for later that the chosen way does not need. Deleting beats adding. Keep the layers and conventions the codebase already has.
- Between two ways of the same size, take the one that is right on edge cases.
- Code you move or merge keeps its error handling and validation.
- A shortcut with a known limit gets a comment: `shortcut: <the limit>, <when to upgrade>`.

Never cut validation at trust boundaries, error handling that prevents data loss, security or accessibility.

For a third-party API, an upgrade, auth or billing, read the official docs for the version in use before writing code.

Build test-first, one slice at a time, so each test says what the code should do rather than what it happens to do:

- Write one failing test for one behaviour, at the public interface a caller uses. Watch it fail for the right reason.
- Write only enough code to make it pass. Then the next slice.
- Test behaviour, not internals. A test that mocks the code's own parts, or works out the expected value the way the code does, proves nothing.
- Pick the interfaces to test yourself, and record them as a decision.

A bug fix starts with a test that reproduces the bug. Keep it only if it clears the keep bar in the `verification` skill; otherwise it is evidence, and you delete it before committing. Find every caller of the code you touch, and fix the cause once, where it lives.

Commit each slice when its tests pass. Keep refactors out of feature commits.

## 3. Hand over

When every slice is built and the checks pass, follow the `full-stop` or `full-send` skill. It runs verification and review and opens the PR.

If several related ideas in the same project are being built at once, they are one batch: build them on one branch, and they ship as one PR.
