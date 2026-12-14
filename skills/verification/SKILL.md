---
name: verification
description: 'Verification gate: use the built change the way its user would, against the plan, and record evidence. Use when a change needs verifying or the user says "show me it works".'
---

# Verification

Verification is the gate that uses the change the way its user would and records what happened. Tests show the code agrees with its tests. Verification shows the change does what the plan said it would, for the person it is for.

Evidence is something you saw yourself in this run: a screenshot, a recording, command output. A claim with no evidence is not verified.

## 1. List the checks

Take the plan's "how we'll know it worked" and turn it into a list of checks. Each check names:

- what its user does (the steps, with real input);
- what they should see;
- the test that guards it: a `file:line` that fails if this check breaks, or `none`.

If the plan has no "how we'll know it worked", write one from the idea, and record that as a decision. Add a check for anything in the diff the plan does not cover, because every change in the diff needs evidence.

## 2. Decide which checks get a test

Every check needs evidence. Only some need a permanent test, and a change with no new tests is normal.

For each check whose test is `none`, add a test only if it clears the **keep bar**. Both must hold:

1. It would catch a realistic future break that types, lint and the existing tests miss.
2. Users would hit that break and it would need an urgent fix, or it guards a high-stakes area: security, permissions or secrets, data loss, migrations, or git safety.

Otherwise the test stays `none`, and the table says in a few words why the evidence is enough. A case added to an existing test or table must clear the bar too. When it does, add it there rather than writing a new test. Delete a test you wrote only to show a fix works before you commit, unless it clears the bar.

Test each test you add: break the line it guards, watch it go red, put the line back, and watch it go green. A test you have never seen fail has not shown anything. The broken line never gets committed.

Also flag a test that asserts on its own mock, works out the expected value with the code under test, or cannot fail.

## 3. Use the change

Run the real thing, on isolated state: a worktree's own data, a test account, seeded fixtures. Never the user's real data, and never production.

Pick the most direct way the change allows:

- **Web or desktop UI:** in T3, use the built-in Browser panel: `preview_status`, then `preview_open` if no tab can be driven, `preview_navigate`, `preview_snapshot`, and the interaction tools. Use the panel rather than installing another browser tool. Elsewhere, use the harness's browser or computer use. Check 1440 and 390 wide, and reuse the screenshots the `design` skill took when they show the final commit.
- **Mobile:** in T3, use the Device panel (`device_list`, `device_open`, `device_screenshot`).
- **Desktop apps and anything that needs a real screen:** computer use.
- **CLI, library or service:** run the command or call the API the way a user or caller would, and keep the output.
- **A bug fix:** reproduce the bug on the default branch first and keep that evidence, then run the same steps on the fix. The check's evidence shows both.

When the change needs a model turn to show it, use a free replay or mock provider if the project has one, else the cheapest model.

A screen that loads is not a pass. For a page or screen, it also needs: no console errors, no uncaught errors, no 5xx responses, no 401 or 403 where the user is signed in, and real content rather than a blank or placeholder. Check the empty, loading and error states the change touches.

## 4. Record the evidence

For each check, keep the evidence and say what it shows. Command output starts with the command and the commit it ran on, so a reader can tell what produced it. In the PR, give a short table:

```markdown
## Verification

| Check | Result | Evidence | Test |
| --- | --- | --- | --- |
| Saving a draft keeps it after reload | verified | before: ![lost on main](<user-attachments url>) after: ![kept](<user-attachments url>) | `drafts.spec.ts:41` (seen failing, then passing) |
| Empty list shows the empty state | verified | ![empty state](<user-attachments url>) | none: cosmetic, the screenshot is enough |
| Works offline | inconclusive | could not take the device offline in the panel | none |
```

Each check is **verified**, **not verified** or **inconclusive**. Inconclusive is not a pass.

To show images, recordings and logs in a PR, upload them through GitHub's comment box, so the PR holds them as `github.com/user-attachments` links. Never commit evidence to the repo or to a branch.

1. Open the PR in a browser tab signed in to GitHub (T3: `preview_open`). If it is not signed in, ask the user to sign in once in that tab. With no browser tool, ask the user to drag the files into the PR description.
2. Set the files on the comment box's file input (T3: `preview_act` with `action: "upload"` and selector `#fc-new_comment_field`). GitHub uploads them and writes their markdown into the comment box.
3. Read that markdown from the comment box, then empty the box without posting it.
4. Put the markdown in the PR description with `gh pr edit`.

Keep tokens, pairing URLs, emails and other private data out of every screenshot and log.

## 5. Decide

- **Passed:** every check is verified on the latest commit.
- **Not passed:** a check is not verified. Fix the change and verify again, or, if you cannot fix it, it is a blocker for the user.
- **Cannot verify:** you have no way to use the change as its user would. Ask the user through the question tool, saying what you tried and what would let you verify it.

Any later commit that touches behaviour, including a fix from review, needs the affected checks run again.
