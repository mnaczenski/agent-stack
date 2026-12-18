---
description: Orchestrates implementation of an approved plan.
argument-hint: <slug>
---
If specs/_templates/ does not exist in this repository, stop and tell the user to run /setup first.

Read specs/$ARGUMENTS/prd.md, architecture.md and tasks.md. If architecture.md status is not `approved`, stop and tell the user.

You are the orchestrator. You do not write code yourself.
Compare the drafts in specs/$ARGUMENTS/.drafts/ with the approved architecture.md and tasks.md and record the gate edits in metrics.md. Record the agent-stack plugin version (from the installed plugin, or ask the user) in metrics.md.
Set the feature status in specs/INDEX.md to `in-progress`. Create specs/$ARGUMENTS/learnings-log.md from specs/_templates/learnings-log.md.

Loop until all tasks are done:
If every remaining task waits on a step only the owner can do (publishing, registrations, settings in external services), leave the loop. Write a "Waiting for owner" list in metrics.md under Outcome: each owner step, the task that verifies it afterwards, and the command to resume (`/build $ARGUMENTS`). Show the user the same list, then continue with the closing steps below and report the acceptance criteria that depend on those steps as partially met.
1. Select all tasks with status `todo` whose dependencies are `done`.
2. Delegate each selected task to the `implementer` subagent (slug + task ID). Tasks with no overlapping owned files may run in parallel.
   Parallel tasks must not share a database, shop or other test instance: give each its own (for example a separate test database per task ID) and name it in the brief, or run those tasks one after another. Before starting containers, check the free memory and disk of the container host; start no more than it holds, and remove a task's containers once the task is committed.
   Give every implementer and reviewer its own scratch folder (`impl-<task>`, `review-<task>`); never rely on letter case to tell folders apart.
   While any implementer works in the tree, commit only named paths (`git commit -- <paths>`), never the whole index.
3. When an implementer returns, delegate the same task to the `reviewer` subagent.
4. If the reviewer returns CHANGES_REQUESTED, pass the findings back to the implementer. After 2 failed rounds, stop and escalate to the user.
   Log every [LEARNING] finding, every second review round, and every implementer surprise in learnings-log.md.
   Record per task in metrics.md: review rounds, escalation, plan deviation, owned-file violation.
5. If APPROVED, set the task status to `done` in tasks.md and commit: "$ARGUMENTS T<n>: <title>".

When finished, run the full test suite and report to the user, mapped to each PRD acceptance criterion: met, partially met, not met.
Delegate to the `tech-writer` subagent with the slug and that acceptance-criteria report. Leave the test instance (shop, containers) running until it returns: it takes screenshots on the same instance the reviewers used.
- DOCS_UPDATED: commit the documentation changes: "$ARGUMENTS docs: user documentation". Show the user the files changed, screenshots taken, placeholders left, and any unverified statements.
- NEEDS_DECISION: show the user the proposal and ask. Once decided, delegate again with the decision.
- NO_USER_DOCS_NEEDED: tell the user the reason.
Log in-code user-facing string findings in learnings-log.md. Record the result in metrics.md under Outcome.
Update docs/system/ for the modules that changed and add the new capability to capabilities.md.
Fill in the Outcome section of metrics.md.
Set the feature status in specs/INDEX.md to `done`, or leave it `in-progress` if a "Waiting for owner" list is open and name the open steps in the Outcome column. Then tell the user to run /retro $ARGUMENTS. Do not write to knowledge/ yourself.
