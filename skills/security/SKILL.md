---
name: security
description: 'Security review of what a change adds, before a council on code or when the user asks: high-confidence, exploitable holes only.'
---

# Security

A focused security review of what this change adds: injection, auth bypass, secrets and crypto, code execution, data exposure. It reports only findings it is confident someone could exploit. It is not a general review and does not look at problems that were there before the change.

## When

- Every council on a change to code runs it before round 1. Other changes rely on the `sol-loop` reviewer, whose brief covers security holes.
- The user says "security".

## How

1. Start one reviewer in a fresh run (in T3, `delegate_task` with `role: "review"`; elsewhere, the harness's subagent tool). Give it the whole of [references/review-prompt.md](references/review-prompt.md), with `<base>` filled in, and add that a model's output counts as untrusted input, like a user's: it can carry SQL, a script tag or a shell command. It reads code only: no edits, no commands beyond the git and read commands the prompt lists.
2. For each finding it returns, start a separate fresh run in parallel with the prompt's "False positive filtering" section and that one finding. Each scores the finding from 1 to 10.
3. Keep only findings scored 8 or higher.

## What happens to a finding

- Each kept finding goes into the review ledger as a blocker, with its file, line, exploit scenario and fix.
- Fix it with the smallest change that closes the hole, and add a test that shows the exploit no longer works where the project can test it.
- If you think a kept finding is wrong, say why with evidence. A security finding you do not fix stays open for the user to decide; it is never declined silently.
- In the PR, list each finding and what was done about it. If there were none, say "Security: no findings".
