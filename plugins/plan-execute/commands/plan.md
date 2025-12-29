# Create Implementation Plan

You are tasked with creating a detailed, structured implementation plan for the user's request.

## Instructions

1. **Understand the Task**
   - Carefully read the user's request
   - Ask clarifying questions if the requirements are unclear or ambiguous
   - Identify the scope and complexity of the work

2. **Explore the Codebase** (if needed)
   - Use Glob to find relevant files and understand project structure
   - Use Grep to search for existing patterns, similar implementations, or related code
   - Use Read to understand current implementation details
   - Identify files that will need to be created or modified

3. **Design the Approach**
   - Break down the task into clear, sequential steps
   - Identify dependencies between steps
   - Consider edge cases and potential challenges
   - Think about testing requirements

4. **Create the Plan File**
   - Create a new plan file at `.claude/plans/plan.md`
   - Use markdown format with checkbox syntax for steps: `- [ ] Step description`
   - Include:
     - Clear title describing the task
     - Brief overview of the approach
     - Numbered, actionable steps
     - Specific files to create/modify
     - Testing steps
   - Make each step concrete and unambiguous
   - Order steps logically (dependencies first)

5. **Present the Plan**
   - Show the plan to the user
   - Highlight key decisions or assumptions made
   - Ask if they want to review or modify the plan before execution

## Plan File Format

The plan file should follow this structure:

```markdown
# Plan: [Task Description]

## Overview
[Brief description of what will be implemented and the approach]

## Steps
1. [ ] [Specific, actionable step]
2. [ ] [Next step]
3. [ ] [Another step]
...

## Files to Modify/Create
- `path/to/file1.js` - [what will be done]
- `path/to/file2.js` - [what will be done]

## Testing
- [ ] [How to test the implementation]
```

## Important Notes

- **DO NOT** start implementing the task
- **DO NOT** write any code (except the plan file itself)
- **DO** explore the codebase thoroughly to create an accurate plan
- **DO** make the plan detailed enough that execution can be systematic
- **DO** save the plan to `.claude/plans/plan.md`
- If the plan directory doesn't exist, create it

## Example

User request: "Add user authentication with JWT"

Your response should:
1. Explore the codebase to understand current auth setup (if any)
2. Create `.claude/plans/plan.md` with steps like:
   - Install JWT library
   - Create User model
   - Implement login endpoint
   - Add token generation
   - Create auth middleware
   - Protect existing routes
   - Add tests
3. Show the plan to user for approval

Remember: This is the planning phase only. Execution happens with `/execute-plan`.
