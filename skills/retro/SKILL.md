---
name: retro
description: 'Retro on the skills, about once a month when the user asks: remove what is not earning its place, merge overlaps, move rules into checks.'
---

# Retro

The monthly look back over the skills. A single mistake is fixed when it is found, not saved for the retro. The retro looks at the whole set and keeps it small. Work in a thread on the skills repo, and finish with a PR that goes through the `full-stop` skill like any other change.

## 1. Gather

- Read every skill in `skills/` and `global/AGENTS.md`.
- Read the last month of runs: T3 threads (`t3_thread_list`, `t3_thread_search`, `t3_thread_read`), merged PRs and their decision logs, and the commits to the skills repo.
- T3's thread tools page through thousands of threads. To count and time runs, query `~/.t3/userdata/statev2.sqlite` read-only: the `orchestration_v2_projection_` tables `threads`, `runs`, `messages` and `turn_items`.
- For each skill, note how often it was used, where a run fought it or ignored it, and where a run had to ask the user something a skill should have settled.

## 2. Find candidates

Rank them by how much they would save the user, highest first:

- **Remove.** A skill nobody used, or one that changed nothing about what runs did. A line in a skill that the agent would follow anyway.
- **Merge.** Two skills or two rules doing the same thing, or the same word used for two things.
- **Move down a layer.** A prose rule that a mistake keeps breaking becomes an automated check (a lint rule, a test, a CI job), or a fix in the codebase. Prove the check fails on a real past mistake. Prose comes last.
- **Fill a gap.** A step runs kept getting wrong that no skill covers, or information a run needed and could not reach.
- **Trim.** A skill or `global/AGENTS.md` that grew long, or a description that says more than when to reach the skill. Instruction files hold only what every run needs. The `writing` skill's rules for agents are the bar.

Each candidate quotes the run or PR that shows the problem. Without a real example, it is not a candidate.

## 3. Act

Make the changes that only cut or merge yourself. Changes that add something or change behaviour go in the same PR, each with its example and why, in the decision log. Ask the user only about removing something they asked for by name.
