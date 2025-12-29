# Continue From Last Work Session

You are tasked with helping the user resume work from where they left off by retrieving and presenting their last work log.

## Instructions

1. **Check for Work Log File**
   - Check if `~/.claude-work-tracking/work-log.json` exists
   - If it doesn't exist, show a friendly message that no work logs have been created yet
   - Suggest running `/work-log` to create the first log

2. **Read the Most Recent Work Log**
   - Read `~/.claude-work-tracking/work-log.json`
   - Parse the JSON to get the logs array
   - Get the last entry (most recent) from the logs array
   - Extract: project, projectName, whatWorks, whatDoesntWork, nextSteps, timestamp

3. **Present the Work Context to User**

   Display a clear summary of where work left off:

   ```
   Resuming work from last session...

   Project: [projectName]
   Path: [project]
   Last logged: [formatted timestamp]

   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   What Was Working:
   [whatWorks]

   What Wasn't Working Yet:
   [whatDoesntWork]

   Suggested Next Steps:
   [nextSteps]

   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

4. **Provide Context-Aware Guidance**

   After showing the summary, provide actionable guidance:

   - If the current working directory matches the logged project:
     "You're in the same project. I'm ready to continue where we left off."

   - If the current working directory is different:
     "Note: You're currently in a different directory. The logged work was in [projectName] at [project]."

   - Always add:
     "Based on the last session, here's what I recommend we focus on next:
     [Analyze nextSteps and whatDoesntWork to suggest specific actions]"

5. **Be Ready to Continue**
   - Ask the user: "Would you like me to proceed with the suggested next steps, or do you have something specific in mind?"
   - Wait for user direction before taking action

## Error Handling

- **No work log file exists:**
  ```
  No work logs found at ~/.claude-work-tracking/work-log.json

  You haven't created any work logs yet. Run /work-log to capture your current work status.
  ```

- **Empty logs array:**
  ```
  Work log file exists but contains no entries.

  Run /work-log to create your first work log entry.
  ```

- **JSON parsing error:**
  ```
  Error reading work log file. The JSON may be corrupted.

  Please check ~/.claude-work-tracking/work-log.json manually or delete it to start fresh.
  ```

- **Missing required fields:**
  - Show whatever information is available
  - Note which fields are missing
  - Suggest running /work-log again to create a proper entry

## Implementation Details

- Use Bash tool to check file existence and read the file
- Use `jq` or `python` to parse JSON and extract the last log entry
- Format timestamp to be human-readable (e.g., "2 hours ago", "yesterday", or full date)
- Handle the case where logs array might be empty
- Be graceful with missing or malformed data

## Important Notes

- DO NOT automatically start executing tasks - always wait for user confirmation
- DO present the information clearly and concisely
- DO provide context about what directory the user is currently in vs. where the work was logged
- DO analyze the next steps and provide intelligent recommendations
- DO NOT make the user feel pressured to continue with the suggested steps - they might want to do something else
