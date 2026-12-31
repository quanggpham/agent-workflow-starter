# Task messages

The orchestrator copies one message, adds the shared part below it, fills in every `<...>` and sends it. An agent only follows the guides if the message tells it to read them, so keep the first line of each message. The role files already say how to work, so a message only says which role, which plan, and what is allowed on this machine. A new requirement goes into the plan, not here.

## Shared part, add below every message

```
Repo: <path>.
Do not commit, push, stash, reset or check out. Do not start other agents.
Never open or print `.env`. If a command needs its values: <how to load them without printing>.
Files that belong to other work, leave alone: <list, or none>.
Environment: <OS, shell, special tool paths>.
Services: <what is running, what you may stop or start, what you must never delete>. Leave everything running as you found it.
Put temporary files in a new directory outside the repo. Stop every process you start, by its process id.
The final report is a message, not a file. If something was not run, say so.
```

## Reviewer, checking the plan

```
First read `AGENTS.md` and `docs/agents/reviewer.md` and follow them. Start your report with the list of guide files you read.
You are the independent reviewer of a plan, before any code exists. Change no files.
Plan: <path>. Design: <path and sections>. Related code: <files>.
Follow "Reviewing the plan, before coding" and "Findings" in your role file.
Check what the plan claims about libraries and services against their source or official docs. Say which claims are verified, wrong or not verifiable, each with its source.
Anything the task does not need is also a finding.
Report: verdict, findings, claims checked.
```

## Builder

```
First read `AGENTS.md` and `docs/agents/builder.md` and follow them. Start your report with the list of guide files you read.
You are the builder. Approved plan: <path>. It decides scope and acceptance criteria. Design: <path and sections>.
You may edit only: <files and directories>, and in the plan only the evidence column and "Departures from the plan".
Where a test must fail when the code is wrong: try the wrong version temporarily, record that the test failed, then restore the code.
Remove the data your tests create, and check that it is really gone.
Measurements: <how long, under what conditions>. Report the real numbers even if they miss the target.
Report in the format of your role file.
```

## Reviewer, checking the code

Always a new session. Do not include your opinion or the builder's report.

```
First read `AGENTS.md` and `docs/agents/reviewer.md` and follow them. Start your report with the list of guide files you read.
You are the independent reviewer of the code. Change no files.
Review: the uncommitted changes on top of <commit>, including new files not in git yet. Plan: <path>. Design: <path and sections>.
Follow the order in "Reviewing the code" in your role file.
Try to break the code with your own experiments, and check that the tests fail when the code is wrong. Test modified versions in a copy outside the repo.
Is anything more complex than the task needs?
Report: verdict, findings, what you ran with real results, what you did not check.
```

## Builder, fixing findings

Send to the same builder session if it is still open. In a new session, start from the builder message above and add this.

```
Fix only these findings, under the same rules as before:
1. <file:line, what is wrong, how to expose it>
Then rerun every check in `AGENTS.md`. Report in the format of your role file.
```
