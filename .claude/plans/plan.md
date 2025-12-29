# Plan: Work Tracking Plugin

## Overview

Create a Claude Code plugin that helps maintain work continuity across sessions. When you're working on something (like implementing a feature with the plan plugin) and need to stop mid-work, you can:
1. Run `/work-log` to capture what's done and what's still pending
2. Later, run `/work-continue` to resume from where you left off

Data will be stored in `~/.claude-work-tracking/` (home directory) so work status persists across all projects.

## Steps

1. [ ] Create plugin directory structure (`plugins/work-tracking/`)
2. [ ] Create plugin manifest (`plugins/work-tracking/.claude-plugin/plugin.json`)
3. [ ] Add plugin to marketplace catalog (`.claude-plugin/marketplace.json`)
4. [ ] Create `/work-log` command file
5. [ ] Create `/work-continue` command file
6. [ ] Update README.md with work-tracking plugin documentation
7. [ ] Test both commands locally

## Files to Create

### Plugin Configuration
- `plugins/work-tracking/.claude-plugin/plugin.json` - Plugin manifest with metadata and command definitions
- `plugins/work-tracking/commands/work-log.md` - Command to log current work status
- `plugins/work-tracking/commands/work-continue.md` - Command to resume from last logged state

### Documentation
- `README.md` - Add work-tracking plugin section

### User Data (created at runtime)
- `~/.claude-work-tracking/work-log.json` - Store work session logs with status

## Data Structure

### work-log.json format:
```json
{
  "logs": [
    {
      "id": "uuid",
      "timestamp": "2025-12-29T14:30:00Z",
      "project": "/path/to/project",
      "projectName": "project-name",
      "whatWorks": "User authentication is implemented, tests passing",
      "whatDoesntWork": "Password reset email not sending, need to configure SMTP",
      "nextSteps": "Configure email service, test password reset flow"
    }
  ]
}
```

## Command Specifications

### /work-log
- Analyzes current project state (git status, recent commits, file changes)
- Asks Claude to summarize:
  - What has been completed/working
  - What is not working yet or incomplete
  - Suggested next steps
- Captures current working directory as project context
- Stores the log entry in `~/.claude-work-tracking/work-log.json`
- Shows confirmation of what was logged

### /work-continue
- Reads the most recent work log from `~/.claude-work-tracking/work-log.json`
- Presents the previous status to Claude and the user:
  - What was working
  - What wasn't working
  - Next steps that were identified
- Asks Claude to continue from where work left off
- Instructs Claude to focus on the incomplete items

## Testing

- [ ] Test `/work-log` - verify it analyzes project state and creates log entry
- [ ] Test `/work-log` multiple times - verify logs accumulate properly
- [ ] Test `/work-continue` - verify it reads last log and presents context
- [ ] Test `/work-continue` when no logs exist - verify graceful error handling
- [ ] Test plugin installation: `claude --plugin-dir ./plugins/work-tracking`
- [ ] Verify both commands appear in Claude Code command list

## Notes

- All commands will use Bash tool to read/write JSON files in home directory
- Will use `~/. claude-work-tracking/` as the data directory
- JSON parsing and writing will be done via Node.js/jq or Python
- Each command file is a markdown document with Claude instructions
- Error handling: gracefully handle missing files, corrupted JSON, etc.
- Consider adding export functionality in future (CSV, markdown reports)