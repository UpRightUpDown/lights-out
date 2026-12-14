---
name: grilling
description: 'Grilling: rounds of questions until the direction of an idea or plan is clear. Only when the user asks, as in "grill me".'
---

# Grilling

Grilling is a session where you ask the user question after question until the direction is clear. It happens only when the user asks for it.

## How it works

Map the idea as a tree of decisions: every decision branches into the decisions that depend on it. The questions you can ask now are the ones whose prerequisites are already settled.

Work in rounds. Each round, ask every question you can ask now, numbered. Then wait for the answers before the next round. A question that depends on another open question waits for a later round.

Ask each round through the question tool, so the thread shows it is waiting.

```
Q1. <short title>
<the question, with the choices if there are any>

Q2. <short title>
<...>
```

Leave each answer to the user: give no recommended answer and no default, unless the user asks what you would pick. A decision is the user's when it is about what they want. You can still lay out the choices and what each one costs.

Finding facts is your job, never the user's. If a question needs a fact from the code, the docs or the machine, look it up yourself (in a subagent if it is a big search), and only ask about the decision that remains. While a lookup runs, ask the questions that don't depend on it.

Each round of answers settles some decisions and opens new ones. Work out the next round from what is now settled.

## Ending

Grilling ends when no question is left: every branch visited, nothing silently assumed. Then write what was settled into the idea's thread as the plan, or as the starting point for options if the idea is significant. Do not start building until the user says the plan is right.
