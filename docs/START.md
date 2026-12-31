# From an idea to the first task

Use this when the project has no approved design yet. No product code until step 5 is approved. A throwaway experiment that answers one design question is fine; keep it outside the repo.

Every step ends with the user's approval. Explain each choice so the user can justify it to others.

If the whole project fits on about one page, write steps 1 and 3 in one file and skip step 4.

## 1. Requirements: `docs/requirements.md`

Copy the original request word for word, then rewrite it as:

- **Problem:** who has it, and what they do today.
- **Outcomes:** what a user can do when it is done. Give each one a way to prove it: a demo, a test or a number.
- **Limits:** required technology, deadline, number of people, where it runs, expected load.
- **Out of scope:** what is left out on purpose.
- **Open questions:** who can answer each one.

Ask the user only what changes the design. Write everything else down as an assumption and mark it as one.

## 2. Options: `docs/notes/design-discussion.md`

- Name the 2 or 3 hardest parts of the problem. Spend the time there.
- For each big decision: the options, what each costs, a recommendation and the reason.
- Walk through failures: what if this part dies, is slow, receives the same thing twice, or receives it late?
- Check the size now: can these people finish this by the deadline? If not, cut scope before going into detail.

This file is history. It keeps rejected options and old numbers, so nobody builds from it.

## 3. Design: `docs/design/system-design.md`

The only authoritative design. Delete sections with nothing to say.

1. Goal, and what makes it hard
2. Scope: in and out
3. Main parts, what each does, how they talk. One diagram
4. One request followed from start to end
5. Main rules of the domain
6. Data: what is stored, where, which copy is the truth
7. Failures: what happens, what is lost, how it recovers
8. Main decisions: chosen, rejected, why
9. Load target, and what is monitored
10. How each outcome from step 1 will be proven
11. Known limits
12. Appendix: exact details the code must get right, such as tables, message formats, API codes and timeouts

Write the appendix for a part shortly before that part is built, not all at once.

Keep each fact in one place and point to it by section number everywhere else. Each task names the sections to read, so nobody has to read the whole design.

Start with one file. When it no longer fits in one read (roughly 600 lines), move the appendix out, one file per part, such as `docs/design/api.md`. The main file keeps the overview and a link to each part, without repeating its content.

## 4. Design review

Start another agent only if the user says so; otherwise give them the prompt to paste. Use the first message in `docs/agents/prompts.md`, with the design as the plan. Prefer a different vendor from the author.

For each finding: fix it, or decline it with a reason. Recheck only the changed parts. Stop when no serious finding is left. If serious findings remain after 3 rounds, the design is probably too big or a decision is wrong: go back to step 2.

If a mentor, customer or team lead must agree, ask them now, before any code.

## 5. Work plan: `docs/plans/<sprint or milestone>.md`

Split the design into tasks:

| Task | Done when | Needs first | Design section |
| ---- | --------- | ----------- | -------------- |

- Task 1 is a skeleton: it builds, starts, stops and passes the checks.
- Next, get one simple case through every part, from input to stored result. Add more rules and screens after that.
- Put risky parts early, and measure them early.
- "Done when" is something that can be seen or run.
- Say what is done in a temporary way, and what is left for later.

Then fill in `AGENTS.md` from the design. "Must not break" comes from sections 5 to 7. From here on, follow "How to do a task" in `AGENTS.md` for each task.
