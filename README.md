# lights-out

The agent skills I use every day, for Claude Code, Codex and Antigravity, mostly inside [T3 Code](https://github.com/pingdotgg/t3code). You hand over an idea. The agent plans it, builds it, verifies it the way you would use it, has other models review it, and opens a pull request that waits for you to merge.

Point your agent at this repo and ask it to set them up.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-stop` | "full stop" | Takes a batch through its gates to a PR, then waits for you to merge it. The default. |
| `full-send` | "full send" | The same, then merges it. |
| `sol-loop` | "sol loop" | One GPT 6.1 Sol reviewer, with a stand-in if it is down, at most 5 rounds. The default review. |
| `council` | "council", "council N" | Claude, GPT 6.1 Sol and Gemini Neon, scored out of 10, for significant changes (security, data, new dependencies, architecture). Gemini never holds it up. |
| `catch-up` | "catch up", "catch me up" | Gets you back into an old thread: closes and cleans up work that is no longer needed, or brings it up to date and says where it stands. |
| `modernize` | "modernize" | Rebases an old PR and decides whether it should still exist. |
| `verification` | "verify", "show me it works" | Uses the change the way its user would, against the plan's "how we'll know it worked", and records evidence. |
| `building` | "build", "build it" | Writes the plan and builds the chosen way test-first with the least new code, then hands over to full-stop or full-send. |
| `options` | "options" | Offers a few distinct approaches for a significant idea, with mockups when visual; the user picks or combines. |
| `grilling` | "grill me" | Asks round after round of questions until a direction is clear. Only when the user asks. |
| `design` | "design", "polish" | Picks the look before code for anything someone sees, builds to a quality floor, and checks the render for generated-UI tells. |
| `security` | "security" | Finds high-confidence, exploitable vulnerabilities a change adds. Runs before a council on code. |
| `writing` | "writing", "unslop" | Plain, concrete prose with the machine-written tells cut, the words to use, and how to write for agents. |
| `explaining` | "explain this batch", "what happened" | The PR for a batch: what waits on you, a tour of the change, decisions, gates. Also the report on work you did not watch. |
| `wait-what` | "wait what" | Explains again, plainly, from the start. |
| `retro` | "retro" | The monthly look back: remove, merge, and move rules into checks. |

## Install

Copy each folder in `skills/` into your agent's skills folder, and `global/AGENTS.md` to its instructions file, keeping anything of yours that is already there:

| Agent | Skills | Instructions |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `~/.claude/CLAUDE.md` |
| Codex | `~/.agents/skills/` | `~/.codex/AGENTS.md` |
| Antigravity | `~/.gemini/config/skills/` | `~/.gemini/config/AGENTS.md` |

Copy, do not link: links to skill folders break on Windows. Copy `LICENSE` and `NOTICE.md` into the skills folder too: they hold the copyright notices the licenses require copies to keep.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `sol-loop` and `council` need other providers' models. T3 Code gets them with `delegate_task`.

## License

MIT, in `LICENSE`. Many skills are rewritten from other people's MIT and Apache licensed work, credited in `NOTICE.md`.
