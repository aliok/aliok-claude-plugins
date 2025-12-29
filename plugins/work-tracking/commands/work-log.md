# Log Current Work Status

You are tasked with analyzing the current project state and logging what's been accomplished and what remains to be done.

## Instructions

1. **Analyze Current Project State**
   - Use `git status` to see current changes
   - Use `git log -5 --oneline` to see recent commits
   - Use `git diff` to understand what has changed
   - Look at the working directory to understand project context

2. **Capture Project Information**
   - Get current working directory (pwd)
   - Extract project name from directory path or git repository name
   - Note the full project path

3. **Summarize Work Status**

   Based on your analysis, create a clear summary with three sections:

   **What Works:**
   - List features/functionality that are complete and working
   - Note any tests that are passing
   - Mention any successfully implemented components

   **What Doesn't Work Yet:**
   - List incomplete features or functionality
   - Note any failing tests or errors
   - Mention any blockers or issues encountered

   **Next Steps:**
   - Suggest logical next actions to continue the work
   - Prioritize the most important tasks
   - Note any dependencies or prerequisites

4. **Store the Work Log**

   Save the work log to `~/.claude-work-tracking/work-log.json` with this structure:

   ```json
   {
     "logs": [
       {
         "id": "uuid-generated-timestamp",
         "timestamp": "ISO-8601 timestamp",
         "project": "/full/path/to/project",
         "projectName": "project-name",
         "whatWorks": "Multi-line description of what's working...",
         "whatDoesntWork": "Multi-line description of what's not working...",
         "nextSteps": "Multi-line description of suggested next steps..."
       }
     ]
   }
   ```

   Implementation details:
   - Create `~/.claude-work-tracking/` directory if it doesn't exist
   - If `work-log.json` doesn't exist, create it with empty logs array
   - If it exists, read it, append the new log entry, and write it back
   - Use `date +%s` for UUID (timestamp-based)
   - Use `date -u +"%Y-%m-%dT%H:%M:%SZ"` for ISO-8601 timestamp
   - Use `jq` or `python` for JSON manipulation

5. **Show Confirmation**

   Display a summary of what was logged:
   ```
   Work log saved to ~/.claude-work-tracking/work-log.json

   Project: [project-name]

   What Works:
   [summary]

   What Doesn't Work Yet:
   [summary]

   Next Steps:
   [summary]
   ```

## Error Handling

- If git is not available or not a git repository, still capture file system state
- If `~/.claude-work-tracking/` cannot be created, show clear error message
- If JSON parsing fails, show error and suggest manual inspection
- Handle missing `jq` by falling back to Python for JSON manipulation

## Important Notes

- Use Bash tool to execute all shell commands
- Be thorough in analyzing the project state
- Keep summaries concise but informative
- Focus on actionable information that will help resume work later
- DO NOT make assumptions - base analysis on actual git/file system state
