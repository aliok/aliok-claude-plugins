# aliok's Claude Code Plugins

A collection of custom Claude Code plugins to enhance development workflows.

## Available Plugins

### plan-execute

A two-command workflow for systematic planning and execution of implementation tasks.

**Commands:**
- `/plan [task description]` - Analyze task and create a structured, reviewable plan
- `/execute-plan` - Execute the plan systematically with progress tracking

**Features:**
- Separates planning from execution
- Creates reviewable plans you can edit before execution
- Systematic step-by-step execution
- Real-time progress tracking via TodoWrite
- Resumable if interrupted
- No skipped steps - ensures thorough implementation

**Use Case:**
When you have a complex implementation task and want to:
1. See the full plan before any code is written
2. Review and potentially modify the approach
3. Execute systematically with clear progress tracking
4. Ensure nothing is forgotten or skipped

## Installation

### Add the Marketplace

```bash
/plugin marketplace add aliok/aliok-claude-plugins
```

### Install Specific Plugin

```bash
/plugin install plan-execute@aliok-claude-plugins
```

## Usage Example

### plan-execute Plugin

```bash
# Create a plan
/plan add user authentication with JWT

# Claude explores your codebase and creates .claude/plans/plan.md
# Review the plan, edit if needed

# Execute when ready
/execute-plan

# Claude systematically implements each step with TodoWrite tracking
```

## Plugin Structure

```
aliok-claude-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace catalog
├── plugins/
│   └── plan-execute/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       └── commands/
│           ├── plan.md           # /plan command
│           └── execute-plan.md   # /execute-plan command
└── README.md
```

## Development

See [DEVELOPMENT.md](DEVELOPMENT.md) for instructions on creating and testing plugins.

## Contributing

Feel free to suggest improvements or report issues!

## License

MIT
