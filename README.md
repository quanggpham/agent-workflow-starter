# agent-workflow-starter

Instructions and templates for building software with AI coding agents. They work with one agent, or with several agents that split the work into orchestrator, builder and reviewer.

> **Not rigorously tested.** I wrote these guidelines because they seemed reasonable, not because I measured that they work better than something else. They come out of a single learning project. The full three-role flow has been used there on one task, and `docs/START.md` has never been followed from start to finish. Treat this as a starting point, and change whatever does not fit.

## How to use it

1. Copy `AGENTS.md`, `CLAUDE.md` and `docs/` into the root of your project. If the project already has these files, merge them by hand instead of overwriting.
2. Pick one of two starting points:

| Your project | Tell the agent |
| ------------ | -------------- |
| **New, only an idea or a brief** | "Read docs/START.md and work through it with me from step 1. The brief is: ..." |
| **Already has code or a design** | "Read this project and fill in AGENTS.md. Ask me about anything you are not sure of." Then describe the feature you want |

The first path goes through requirements, options, design, design review and a list of tasks. After that, both paths are the same: one plan per task.

For a large feature in an existing project, borrow steps 2, 3 and 5 of `docs/START.md` before planning single tasks.

## What each file is for

| File | Purpose | Edit it? |
| ---- | ------- | -------- |
| `AGENTS.md` | Rules that every agent reads | **Yes**, fill in every `<...>` |
| `CLAUDE.md` | One line that makes Claude Code read `AGENTS.md` | No |
| `docs/START.md` | From an idea to the first task | No |
| `docs/agents/orchestrator.md` | Plans, hands out work, decides the next step | No |
| `docs/agents/builder.md` | Writes code and provides evidence | No |
| `docs/agents/reviewer.md` | Checks independently, changes nothing | No |
| `docs/agents/prompts.md` | Task messages for each role | The orchestrator fills one in for each handover |
| `docs/plans/TEMPLATE.md` | Plan for one task | Copy it to a new file for each task |

## How one task runs

1. The orchestrator writes a plan. The reviewer comments on it once. **You approve it.**
2. The builder follows the plan and records evidence.
3. The reviewer starts in a new session and tests the work again. Serious findings are fixed, in 3 rounds at most.
4. The orchestrator explains the change to you, points out the lines that matter most and says what happens when it fails.
5. Nothing is committed until **you agree**.

A small task needs only one agent. Use all three roles when a mistake would lose data, give a wrong result or open a security hole.

## Lessons so far

- **Check that the scope fits the deadline before designing in detail.** Otherwise you end up cutting parts that are already designed.
- **Put requirements in the plan, not in the chat.** The reviewer reads the plan, so nobody checks a requirement that was only mentioned in a message.
- **Give every requirement a row of evidence.** Without one it is easy to miss.
- **Read the whole report, not just "done".** "Done" only means the agent finished running.
- **Use a reviewer from a different vendor than the builder**, and do not tell it what anyone else thinks of the code.
- **Check that tests clean up their own data.** The builder and the reviewer can both miss this.

## Adapting it

- **Language:** agents talk to you in the language you use. Files and messages between agents are in English by default; change that at the top of `AGENTS.md`.
- **Learning from the code:** ask the agent to add a reading guide and a few questions to step 4 of "How to do a task" in `AGENTS.md`.

## License

[MIT](LICENSE)
