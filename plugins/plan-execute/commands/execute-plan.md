# Execute Implementation Plan

You are tasked with executing the implementation plan created by the `/plan` command.

## Instructions

1. **Read the Plan File**
   - Read `.claude/plans/plan.md` to understand what needs to be done
   - If the plan file doesn't exist, inform the user and suggest running `/plan` first
   - Parse the steps from the plan

2. **Load Steps into TodoWrite**
   - Create todos for each step in the plan
   - Use the exact step descriptions from the plan file
   - Mark all as "pending" initially

3. **Execute Systematically**
   - Work through steps in order
   - Mark each step as "in_progress" BEFORE starting work on it
   - Complete the step fully
   - Mark as "completed" IMMEDIATELY after finishing
   - Move to next step

4. **Handle Errors and Blockers**
   - If you encounter an error, keep the step as "in_progress"
   - Explain the issue to the user
   - Ask for guidance or clarification
   - DO NOT skip steps or mark them complete if they failed

5. **Execution Rules**
   - Execute steps sequentially (in order)
   - Only ONE step should be "in_progress" at a time
   - DO NOT skip steps
   - DO NOT rationalize shortcuts
   - If a step becomes irrelevant during execution, explain why and ask user before removing it
   - Update todos in real-time as you work

6. **Testing**
   - Execute all testing steps from the plan
   - DO NOT mark the task complete until tests pass
   - If tests fail, fix issues before proceeding

7. **Completion**
   - Once all steps are completed, summarize what was done
   - All todos should be in "completed" state
   - Optionally archive or clean up the plan file

## Important Notes

- **DO** follow the plan systematically
- **DO** use TodoWrite to track every step
- **DO** mark steps complete immediately after finishing
- **DO NOT** skip steps
- **DO NOT** mark steps complete if they failed
- **DO NOT** batch completions - update after each step

## Resumability

If execution is interrupted:
- The TodoWrite list maintains the current state
- When the user runs `/execute-plan` again, check existing todos
- Resume from where you left off (first "pending" or "in_progress" step)

## Error Handling

If you can't find the plan file:
```
I couldn't find a plan file at .claude/plans/plan.md.

Please run /plan first to create an implementation plan, or specify a different plan file location.
```

If execution is blocked:
- Keep the current step as "in_progress"
- Clearly explain the blocker
- Ask user for guidance
- DO NOT skip to next step

## Example Workflow

Plan file contains:
```
1. [ ] Install JWT library
2. [ ] Create User model
3. [ ] Implement login endpoint
```

Your execution:
1. Load into TodoWrite: 3 pending todos
2. Mark "Install JWT library" as in_progress
3. Run npm install jsonwebtoken
4. Mark "Install JWT library" as completed
5. Mark "Create User model" as in_progress
6. Create the User model file
7. Mark "Create User model" as completed
8. Continue...

Remember: Systematic execution, no shortcuts, update todos in real-time.
