# Task Checklist

This is a general-purpose example. At the start of a task, define the goal and completion criteria and replace action items with concrete steps for the actual work.

## Maintenance Rules
- Check an item only after the work and necessary verification are complete.
- Do not mark failed, blocked, or unexecuted items as complete.
- Remove unnecessary items or leave them unchecked and label them `Not applicable — reason`.
- Update the checklist after major steps or when the task status changes.
- Record verification commands or methods and actual results.
- When working on multiple tasks, keep records in task-specific sections or separate files.
- Record lasting project rules in AGENTS.md.

## Goal and Scope
- Goal:
- Work targets:
- Completion criteria:

## Current Status
- Phase: choose Preparation / Implementation / Verification / Complete / Blocked
- Next action:
- Blocker: record if applicable

## 1. Preliminary Review
- [ ] Reviewed applicable AGENTS.md files and relevant documentation.
- [ ] Inspected relevant code, configuration, and existing changes.
- [ ] Understood the requested outcome and scope of changes.
- [ ] Identified the required execution and verification methods.

## 2. Actions
<!-- Replace the items below with concrete steps for the actual task. Add or remove items as needed. -->
- [ ] Action item 1:
- [ ] Action item 2:
- [ ] Action item 3:

## 2-1. Orca Orchestration

Use when work is assigned to Orca workers.

- Run ID, Task ID, Dispatch ID, agent, and worktree or branch.
- [ ] GPT defined the goal, editable paths or assets, dependencies, acceptance criteria, and verification commands.
- [ ] GPT started a separate Claude worker session and recorded the dispatch receipt.
- [ ] Support workers, if used, each have an output, a write scope, and dependencies recorded. Shared editor changes have one active writer.
- [ ] Claude reported changed paths, verification results, and unresolved gaps through `worker_done`.
- [ ] GPT reviewed the actual diff and behavior, sent any rework through Orca, and verified the revised result.
- [ ] GPT recorded its acceptance decision, supporting evidence, and remaining limitations.
- Artwork job ID, 2D or 3D, Tripo original and GPT-refined paths, and handoff record, when applicable.
- User decision or approval, when applicable.

## 2-2. Automation Work

Use when following the `AUTOMATION.md` workflow.

- Job number, work log location.
- [ ] Collected per-area plans and reconciled interface mismatches. Remaining disagreements were raised as open questions.
- [ ] Got and recorded user approval of scope, task order, and external API cost at the plan gate.
- [ ] Every task report includes changed files, commands run and results, and done evidence.
- [ ] A test worker separate from implementation verified the work with the approved criteria.
- [ ] Each role's handoff file holds the latest state and next steps. Resumed work was checked against the handoff and actual state.
- [ ] Merged and pushed only after user approval at the merge gate.

## 3. Verification
- [ ] Confirmed that the changed behavior meets the completion criteria.
- [ ] Checked affected existing behavior within the necessary scope.
- [ ] Resolved discovered issues and repeated necessary verification. If no issues were found, record this item as not applicable.

### Verification Record
| Check | Command or method | Result | Reason for not running or failure |
|---|---|---|---|
| | | | |

Distinguish Pass / Fail / Not run / Not applicable and include supporting evidence where needed.

## 4. Completion
- [ ] Updated necessary documentation.
- [ ] Performed a final review of the changes.
- [ ] Recorded unfinished items and remaining limitations.
- [ ] Explained the changes and verification results to the user.

## Key Decisions
- Decision:
- Reason:

## Remaining Work
<!-- Record 'None' if there is no follow-up work. -->
- [ ] Follow-up action:
