# <Task name>

About one page. The design doc named in `AGENTS.md` is the shared spec: quote only the relevant parts and say which section they come from. If the design does not cover something, ask; do not guess. Delete any section with nothing to say.

**Mode:** solo, two roles or three roles, and why.

**Who:** the model in each role, for example `builder: Codex, reviewer: Gemini`.

## Original request

The user's words, copied exactly, plus the matching task in the sprint plan.

## Outcome

What the user can do when this is done, and how the system responds.

## Constraints

What must stay the same or must not be exceeded in this task.

## Non-goals

What is left out on purpose, and which task will handle it.

## Rules and hard cases

Answer the questions at the end of this file. Every relevant one must become an acceptance criterion, or go under "Non-goals" with a reason.

## Steps

Which files change, in what order.

## Acceptance criteria and evidence

Every requirement in "Constraints" and "Steps" needs a row here. Without a row, nobody has to prove it, so treat it as unchecked.

| Situation | Expected | Command, real result, date run |
| --------- | -------- | ------------------------------ |

**Departures from the plan:** none, or what was done differently and why.

## Review log

Only when roles are used.

| Round | Finding and level | Decision, reason |
| ----- | ----------------- | ---------------- |

---

Questions for finding hard cases. Delete this part when the plan is written.

1. **Input:** what if it is empty, malformed, very large, or exactly on a boundary?
2. **Repetition:** does doing it twice give the same result?
3. **Order, concurrency, time:** what if things arrive out of order, two instances work at once, or two machines' clocks differ?
4. **Start, stop, crash:** what happens on the first run with no data? If it stops after each write and restarts, what is missing or duplicated?
5. **Other parts failing:** if a database, queue or external service is slow or gone, how long do we wait, and then what?
6. **Load:** what happens at the target load, or when one user sends far too much? Does anything grow forever? For code that runs on every request, state how many calls it makes to other services and the expected time in ms, then measure. Making code more complex to make it faster needs measurements from before and after.
7. **Old data:** if a message, key, table or config changes, can existing data still be read?
8. **Security and misuse:** who can call this? What if someone clicks the wrong thing, or clicks twice? Do logs or error messages leak anything?
9. **Monitoring:** where would we see that it is broken? Can it give a wrong result without any error?
10. **Final question:** suppose this part breaks next week. What is the most likely reason?

Risks that this version does not handle go in the design doc, in a list of known limits. Do not write code for them.
