---
name: options
description: 'Options for a significant idea, or one where you would want the user''s view on the approach: a few distinct ways to build it, with mockups when visual, for the user to pick before building.'
---

# Options

For a significant idea, the user picks the approach before anything is built, so a wrong direction costs nothing. Offer a few real options, let the user pick or combine them, and make their pick the plan.

## When

- The idea is significant, or you would want the user's view on the approach. A rule can make an idea significant; nothing makes it ordinary again.
- The user says "options".

If the idea is too unclear to draw options from, ask the user through the question tool whether to grill it instead.

## 1. Ground

Read the code the idea touches, enough to know how it works today and what any option has to fit around. Check what the code really does. Look at how well-built projects solve the same problem, and note which option matches them. Read the project's `GLOSSARY.md` and `docs/adr/` if they exist, and say plainly when an option reverses an ADR.

## 2. Draw the options

Offer two to four options. Design it twice: each option is a different shape for the whole thing, not the same shape with one detail changed. If the first option looks good enough, still draw a second.

Each option gives:

- a name of two or three words;
- what it is, in two or three sentences;
- what the user gets and what it costs: effort, risk, what it rules out later;
- for code, the shape: the main types, functions or modules and how they connect, as a short sketch, not finished code;
- for anything visual, a mockup.

Recommend the option with the best result. Effort, size and scope are costs to state, never the reason for a pick: an option that hides the most behind a small interface is a sign of good design, and a small diff is not. Say which one you would pick and why, and keep your pick first.

## 3. Mockups

When the idea changes what someone sees, make each option a small self-contained HTML file. Put the files in the OS temp folder, not in the repo. Open each in T3's Browser panel (`preview_open`, `preview_navigate`) and take a screenshot. Elsewhere, use the harness's browser. Use realistic content, not lorem ipsum, and show the states that matter: empty, full, error. Each mockup is one direction, drawn from steps 2 and 3 of the `design` skill.

## 4. Ask

Ask through the question tool, so the idea shows as waiting in the inbox. Put everything needed to choose into the question: the options, a screenshot of each mockup, the costs, and your pick. Say that the user can combine options.

## 5. Turn the pick into the plan

Write the plan from what the user picked or combined: what will change and how we'll know it worked. Record the options that were not picked in the decision log, so the PR shows what was weighed. Then carry on with the `building` skill.
