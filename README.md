# contributions-bot

A Claude Code plugin that reviews codebases against project-specific engineering standards defined in a `CONTRIBUTIONS_BOT.md` file.

## How it works

1. Place a `CONTRIBUTIONS_BOT.md` file at the root of any project, containing your engineering standards (coding style, error handling, naming conventions, linting rules, etc.). If not found, the plugin will also look for `CONTRIBUTIONS.md` or `CONTRIBUTIONS`.
2. Run `/review` or ask Claude to "check code against contribution guidelines"
3. Choose a scope: entire codebase, staged git changes, or specific files
4. A reviewer agent audits the code and returns a structured violation report
5. Optionally apply all fixes at once

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- A `CONTRIBUTIONS_BOT.md` file in the target project's root directory

## Installation

```bash
claude plugin install /path/to/contributions-bot
```

Or for development/testing:

```bash
claude --plugin-dir /path/to/contributions-bot
```

## Usage

### Slash command

```
/review              # interactive — asks for scope
/review all          # review entire codebase
/review staged       # review staged git changes
/review src/lib.rs   # review specific file
```

### Natural language

- "Review my code against the contribution guidelines"
- "Check if this code follows project standards"
- "Audit the codebase against CONTRIBUTIONS_BOT.md"

## CONTRIBUTIONS_BOT.md format

The standards file is freeform Markdown. It can contain any engineering standards relevant to your project. See `skills/contributions-review/examples/sample-contributions-bot.md` for an example.

## Plugin components

| Component | File | Purpose |
|-----------|------|---------|
| Skill | `skills/contributions-review/SKILL.md` | Auto-triggers on natural language requests |
| Command | `commands/review.md` | `/review` slash command entry point |
| Agent | `agents/contributions-reviewer.md` | Performs the actual code audit |

## License

MIT
