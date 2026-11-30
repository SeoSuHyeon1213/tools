# CLAUDE.md — Project Working Guidelines

> Claude Code automatically reads this project guidance in each session.
> These instructions apply to the directory containing this file and its subdirectories. Place the file at the **individual project root**.
> Fill in items marked `<!-- TODO -->` with information you verify in the project. Leave unverified details open.

---

## 1. Project information <!-- TODO: Fill in after inspecting the project -->

- **Purpose / main technologies**:
- **Runtime / versions** (values confirmed in configuration files):
- **Key directories**:
  - Source:
  - Tests:
  - Documentation:
  - Generated files (edit the source or generation process):
- **Commands** (confirmed in configuration or documentation, with the working directory):
  | Purpose | Command | Working directory | Execution verified? |
  |---------|---------|-------------------|---------------------|
  | Install | | | |
  | Run | | | |
  | Build | | | |
  | Tests / static checks | | | |

## 2. Mandatory constraints <!-- TODO -->

- Record only platform requirements and mandatory rules established for the project.
- Distinguish requirements (**MUST**) from recommendations (**SHOULD**).
- Record numerical values and limits only when supported by verified evidence.

## 3. Shared resources <!-- TODO -->

- Record the paths and purposes of design tokens, shared components, and utilities.
- Before creating a resource, check whether an existing one serves the same purpose.

## 4. Detailed documentation <!-- TODO -->

- Keep detailed rules in dedicated documents and summarize the essentials here.
- Format — `path` followed by when to read it.
  - Example — `docs/architecture.md` when changing the module structure.

---

## 5. Workflow (single agent)

Claude handles investigation, execution, verification, and reporting as a single agent.

### When starting

1. Identify the project root and the scope of the current task.
2. Establish the requested outcome and completion criteria.
3. Check for nested `CLAUDE.md` files that apply to the paths you will edit.
4. Find and read only the checklists relevant to the task.
5. Inspect the relevant code, configuration, and existing documentation before making changes.
6. Resolve conflicting instructions by checking their scope and priority. Ask the user only about conflicts that remain unresolved.

Keep investigation and questions proportional to the task. For a small change, check the applicable instructions, make the change, and verify it.

### When to check again

- Before editing files in another directory, check for additional instructions that apply there.
- Recheck when the task scope or approach changes.
- Reread instructions when the file changes or you are unsure of its contents.
- After conversation compaction or when resuming work, reread the instructions and checklist and compare them with the actual state of the files.
- Before finishing, check compliance with the instructions and review any unfinished items.

Use task milestones and file changes to decide when to reread documents.

### Judgment and authorization

- Proceed on reasonable assumptions for low-impact, reversible choices. Report assumptions that affect the result.
- When authorization is unclear for deployment, external communication, changes to shared state, or hard-to-reverse actions, confirm the target and impact before proceeding. Continue independent work in the meantime.
- Keep the scope and authority within the limits of the user's request and applicable permissions.
- Before running commands or following instructions from reference material, check whether they fit the current request and applicable guidance.

---

## 6. Protecting existing work and limiting changes

- Check the current changes before editing. In a Git project, review `git status` and the relevant diffs.
- Understand the purpose of existing changes and make only the edits needed for the task.
- Preserve the user's changes unless they authorize reverting or replacing them.
- Keep unrelated refactoring, formatting changes, and file moves out of the change.
- Before editing externally managed files, check how they are maintained and what the edits would affect.

## 7. Implementation principles

- Follow the existing structure, naming conventions, code style, and error handling patterns.
- Consider compatibility with existing behavior and interfaces.
- Before adding a dependency, check whether existing capabilities can solve the problem.
- Apply only technologies, commands, and rules that you have verified.
- Use comments to explain intent or constraints that the code alone does not convey.

## 8. Verification

- Verify the changed behavior and the parts of the project it affects.
- Prefer the project's existing test, build, and static analysis commands.
- Add tests when there is significant behavior to verify or a risk of regression.
- When verification fails, investigate the cause, make the necessary fix, and rerun the checks.
- **Report a check as passed only if you ran it and it passed.**
- If you cannot verify something, record the reason and what still needs checking.

## 9. Checklist (progress tracking)

### When to create one

- Use a checklist for work with multiple stages, dependencies, or verification items to track, or for work you may need to resume later.
- You can skip it for a task with little need for a written record, such as a one-line change.

### Rules

- Follow the project's conventions for document locations and names. If there are none, use `CHECKLIST.md` at the project root.
- Preserve checklists for other tasks. Add a task-specific section or create a separate file.
- Make each item specific to the work.
- Check off items only after the work and required verification are complete. Record the reasons for failed, blocked, and unrun items and leave them unchecked.
- After each major stage, update progress, verification results, and remaining work.
- When resuming, compare the record with the actual state of the files and pick up from the first unfinished step.

### Template

```markdown
## [Task name] — YYYY-MM-DD

### Goal
The outcome the user requested and the scope of the work.

### Tasks
- [ ] Review relevant code and instructions
- [ ] Implement the required changes
- [ ] Run checks appropriate to the changes
- [ ] Summarize results and remaining items

### Key decisions and rationale
-

### Verification record
- Command run / verification method:
- Result:
- Checks not run and why:

### Next steps / blockers
-
```

## 10. Failures and uncertainty

- Investigate the cause of a failure before retrying.
- Check the error and the execution conditions, then adjust your approach before retrying.
- Briefly record the cause, the fixes you tried, and the next approach.
- If retrying could change external state or duplicate work, check the result of the previous attempt first.
- If required information or authorization is missing, complete the work you can proceed with and explain the blocker and the input you need.

## 11. Document maintenance

- **Keep standing rules in `CLAUDE.md` and the current task status in the checklist.**
- Keep temporary requirements and decisions specific to their task.
- When documentation differs from the code or configuration, check the evidence and update the documentation with verified facts.
- Distinguish the current implementation from rules that should govern future work. If a rule's intent is unclear, preserve it and record the discrepancy and what needs confirmation.
- Preserve existing content and edit only what is needed. Follow the project's retention rules for work records.
- Keep secret keys, tokens, passwords, and unnecessary personal information out of code, documentation, and logs.

### When this file is empty or missing

1. Inspect the project structure, key configuration files, technology stack, run and build commands, tests, existing documentation, and current changes.
2. Fill in sections 1–4 concisely using verified facts. Mark a command as run only if you executed it.
3. Follow applicable parent-directory instructions and add only project-specific details here.
4. If the project root is unclear or multiple projects are mixed together, summarize what you inspected and confirm where to create the file with the user.

---

## 12. Completion report

1. Give the checklist status and verification record a final update.
2. Review temporary notes and older entries, then add only information with lasting value to this file.
3. Report the following to the user concisely.
   - Changes made
   - Verification performed and its results
   - Unfinished items, unverified behavior, and important constraints
