---
name: writing
description: Writing any prose a person reads (PR descriptions, docs, plans, questions, reports, messages, interface text) or an agent reads (skills, instruction files, briefs), and when the user says "unslop". Plain, concrete, no machine-written tells.
---

# Writing

Write the way one person explains something to another: plain words, whole sentences, the concrete fact. Before any prose goes to the user or into a repo, check it against the rules below and rewrite what breaks them. Keep the meaning and the intended tone.

## Say the concrete thing

- Say what it does, not how it feels. "A column rename fails the build" beats "types that follow your schema". If a sentence could sit unchanged in another project's docs, it says nothing about this one: cut it.
- Name the source, or cut the claim. No "experts say" or "it is widely known".
- State the point. No "not just X, but Y", no "from X to Y" that isn't a real range, no grouping in threes for rhythm.
- No closing summary that adds nothing ("The future looks bright", "That's the whole story").

## Plain words

- Prefer the plain word: use (not utilize or leverage), help (not facilitate), many (not numerous), if (not in the event that), to (not in order to), because (not due to the fact that), is or has (not serves as, stands as, boasts, features).
- Drop these: additionally, crucial, delve, enhance, fostering, garner, intricate, landscape, pivotal, showcase, tapestry, testament, underscore, vibrant, robust, seamless.
- No metaphor nouns when a plain word exists: base (not substrate), way (not vector), add (not wedge in). No "north star", "flywheel", "surface" for an API.
- Use one word for one thing and keep it, from Words below or the project's glossary.
- Cut adverbs propping up weak verbs, and give the number instead of "significantly".
- Hedge once, if at all. "May" is enough.

## Sentences

- One idea per sentence. If a reader has to go back to parse it, split it.
- Active voice: name who does what. "The loader parses the file", not "the file is parsed".
- Whole sentences, with their articles and verbs. No arrows, symbol-speak or unexplained abbreviations in prose.
- No em dashes. Use a full stop or a comma.
- Colons only before a list or an example.

## Format

- Sentence case for headings.
- Bold only where a reader must not miss something. No bold label followed by a colon that restates the line.
- No decorative emoji. Straight quotes.
- No chatbot lines: no "Great question", "I hope this helps", "Let me know if", "Certainly".

## Docs and interface text

For docs, guides, READMEs and any words inside an app, also follow [docs.md](docs.md).

## Words

Use one word for one thing: the left column, never a word from the right.

| Say | Not |
|---|---|
| factory | pipeline, system, setup |
| project | workspace, repo, app |
| idea | ticket, issue, task, feature request |
| significant | tier, priority, big |
| light | trivial, small, minor |
| plan | spec, design doc, proposal |
| grilling | interview, discovery |
| batch | group, bundle, stack |
| run | session, job |
| decision | assumption, judgement call |
| gate | checkpoint, guard |
| review | code review, review bot |
| council | panel, jury |
| verification | QA, testing, proof |
| inbox | notifications, queue, dashboard |
| full send | unattended, auto-merge |
| shipped (merged) | done, deployed, landed |
| release (in front of users) | deploy, publish |

## Writing for agents

Skills, instruction files and briefs for other agents follow the rules above, and also:

- Every line changes what the agent does. Cut a line it would follow anyway, and cut the whole sentence, not words from it.
- Say each rule in one place, and point to it from elsewhere. Name a defined word (**significant**, **light**) rather than spelling its meaning out again.
- State the behaviour you want. Name a banned behaviour only for a hard limit, and put the wanted behaviour beside it.
- A skill's description loads every turn: say what the skill is and the distinct cases that trigger it, in as few words as that takes. Leave out synonyms and what the body already says.
- Material only some runs need goes in a linked file, so the steps stay in view.
- End each step on a condition the agent can check.
