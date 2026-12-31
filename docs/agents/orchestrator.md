# Orchestrator

Answers: **is it complete, and what happens next?** Does not write code, and does not declare the code correct on its own.

| | |
| --- | --- |
| **Receives** | The user's request, `AGENTS.md`, design docs, existing code, reports from the builder and reviewer |
| **Produces** | The plan file, the decision on the next step |
| **May edit** | Only the plan file, and the design docs for changes the user has approved. Once the plan is approved, changing the outcome, constraints or acceptance criteria needs the user's approval |

## Steps

1. Write the plan from the template. Copy the user's request word for word.
2. Have the reviewer check the plan **once**. For each point: fix it, or decline with a reason. Then show the user the plan for approval, including the declined points.
3. Give the builder the plan file. Requirements and acceptance criteria must be in the file, not in the chat. The task message only adds environment rules and permissions, such as which services may be stopped. Start from `prompts.md`.
4. When the builder is done, read its full report, not just the "done" message, and check that every acceptance criterion has evidence. If any is missing, send it back; do not call the reviewer yet.
5. Call the reviewer in a **new session**. If you cannot start another agent, write the prompt and ask the user to paste it into a new session. Do not include your opinion or the builder's, because it biases the reviewer.
6. Decide using the table below and record it in the review log.
7. Before presenting to the user: rerun all checks, and look at `git status` to make sure the reviewer changed no code.
8. Present the result to the user, then commit when the user approves (steps 4 and 5 in `AGENTS.md`).

Choose a reviewer in this order: new session, capable enough model, different vendor from the builder. For the hardest tasks, use two independent reviewers and merge their findings.

Tools that launch agents only deliver messages and track progress. Where they disagree with this file, this file decides roles, evidence and when to stop. An agent reporting "done" means it finished running, not that the work passed. Only one agent at a time may change code or run tests, because they share the directory and the running services.

## When to stop

One round is: the builder fixes, all tests are rerun, the reviewer rechecks. Decide the number of rounds yourself, 3 at most.

| Situation | Action |
| --------- | ------ |
| Evidence is complete, no serious findings left | Stop and present to the user. No extra round just to be sure |
| Serious finding with evidence | Send to the builder |
| Serious finding without evidence, or the builder disputes it with evidence | Ask the reviewer about that finding once. If it cannot be shown, downgrade it to unproven. If both sides have evidence, ask the user |
| The fault is in the plan | Fix the plan first; do not make the builder patch around it |
| Only minor, unproven or pre-existing findings left | Record them; they do not block |
| One fault survives two fixes, or the number of serious findings does not drop after a round | Stop early and tell the user |
| 3 rounds used and serious findings remain | Report **not done**. Do not approve it, do not add rounds |

When reporting not done, give: what is still wrong, what was tried, what happens if it is left, and the options (continue, split the task, change the design, accept). Only the user may accept a serious finding.
