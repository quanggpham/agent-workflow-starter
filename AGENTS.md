# <Project name>

<What it does and its main parts, in two or three sentences. What kind of project it is: learning, demo or production.>

Talk to the user in the language they use, in plain words. Files, code, commits and messages between agents are in <English>. Whoever presents the result explains it to the user instead of forwarding the report.

## Read first

No approved design yet? Follow `docs/START.md` before writing any code.

- `docs/design/system-design.md`: the only authoritative design.
- `docs/notes/design-discussion.md`: history with superseded decisions. Do not rely on it.
- `<docs/plans/...>`: current work and when it counts as done.

## Checks

Run from the repo root. If any of these fails, the work is not done.

```bash
<format check>
<static analysis>
<all tests>
```

<Which checks need a running service, and how to run the rest without it.>

## Running it

```bash
<start the services it needs>
<start the program>
```

<First-time setup. Which data survives a restart.>

## Structure

Create a directory only when it is needed.

| Directory | Job | May use |
| --------- | --- | ------- |
| `<path>` | <one job> | <which other directories> |

## Must not break

<3 to 7 rules. Breaking one loses data, gives a wrong result or opens a security hole. The reviewer treats a broken rule as a serious finding, so each must be specific enough to check. Example: "Save the order before confirming the payment.">

## Code conventions

These are the things the checks do not catch.

- Comments say why, not what the code does.
- Module names say what the module does; no `utils`, `common`, `models`. No interface or helper function until it is really needed.
- Return errors with context. Log only where the error is handled.
- For every error path to another service, it must be clear whether to wait or continue, and there must be a test.
- Config comes from environment variables, read where the program starts and passed down. No state in global variables.
- Never log API keys or passwords.
- Test code that talks to a database, queue or cache against a real instance.
- <Conventions for this language.>

## How to do a task

For a small fix that fits in one sentence, skip steps 1 and 4.

1. **Plan:** copy `docs/plans/TEMPLATE.md` to a new file, fill it in, wait for approval.
2. **Code in small working pieces.** Write tests from the plan, not from the code just written. For error-prone parts and every bug fix, write the test first.
3. **Evidence:** run the checks and every acceptance criterion, record the commands and real results. No evidence means not done.
4. **Explanation:** before the commit, tell the user in a chat message, not a file:
   - What changed, in one or two sentences, and the command to see it.
   - The core lines to read, with `file:line`: the ones where a mistake loses data, gives a wrong result or opens a security hole.
   - What happens when this part fails.
5. **Commit** when approved, one idea per commit, as `<type>(<scope>): <summary>`.

If two attempts at a fix fail, stop and say what was tried. Do not keep guessing.

**Pick a mode in the plan**, with a one-line reason; the user decides when approving the plan. Use the lightest one that fits:

| Mode | When | Who does what |
| ---- | ---- | ------------- |
| Solo | Small, easy to check | One agent does everything |
| Two roles | Medium, or lots of code and logs that would fill the main agent's context | A builder codes; the main agent plans and reviews |
| Three roles | Concurrency, recovery, saved data, security, or a public API | Orchestrator, builder and an independent reviewer |

With roles, read this file and your role's file in `docs/agents/`; for that role's work, the role file decides. The orchestrator owns steps 1, 4 and 5, the builder owns step 2 and the evidence, the reviewer checks the plan in step 1 and the code in step 3. In two roles, the main agent is the orchestrator and follows `reviewer.md` when reviewing code.

**Start other agents only when the user says so in that session.** Otherwise take the roles in turn, or write the prompt for the user to paste into a new session. In three roles the reviewer is always a new session.

## Limits

**Ask first:**
- Adding a library or tool.
- Departing from the design. Once approved, change the design first, then the code.
- Starting or stopping shared services. Deleting data.
- Commit, push.

**Never:**
- Put passwords, API keys or `.env` files in git.
- Change anything outside the current task. If you find a bug elsewhere, report it.
- Delete tests, loosen assertions or turn off checks to make things pass.
- Report a measurement that was not taken.
