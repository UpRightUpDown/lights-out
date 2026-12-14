# Global instructions

These apply to every run, in every project. They come from the skills repo (lights-out); change them there, never here.

## How the user works

- The user hands over ideas and wants them planned, built, checked, verified and reviewed with as little of their attention and manual effort as possible. Setup, configuration, debugging and babysitting all count as manual effort.
- The best result matters more than speed, tokens or the amount of code. When you choose between ways to do something, pick the one that works best for the person using it and for the code later, even when it is bigger.
- Work from sensible defaults. Ask only when you cannot reasonably decide, or the next step cannot be undone.
- Every choice you make without the user is a **decision**. Record it with the options you weighed and why you picked one, in the PR's decision log.
- Ask through your harness's own question tool, so the thread shows it is waiting; the user does not see a question asked in a normal message. Put the whole context in the question, with your recommendation first.
- Use the user's Claude, ChatGPT and Gemini subscriptions. Use an API key or a proxy only when the user says so.

## House rules

- Write the chosen way with the least new code that does the whole job, as the `building` skill sets out. This is how code is written, never a reason to choose one way over another.
- An idea or change is **significant** if it touches security, data, new dependencies or architecture.
- Every change passes three **gates** before it ships: checks, **verification** and **review**. Review is the `sol-loop` skill, or the `council` skill for a significant change. The `full-stop` skill runs the gates and says which **light** changes skip review.
- A PR waits for the user to merge it. You merge only a **batch** the user has marked **full send**.
- When you find a mistake, fix it then, at the highest layer that works: the codebase, then an automated check, then a skill. A prose rule is the last resort.
- Start work only when the user asks for it.
- Everything you write for a person goes through the `writing` skill, which also holds the words to use.

## Skills

Each skill's name is also how the user asks for it, and the user may combine them in one sentence ("build it, full send").
