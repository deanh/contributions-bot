---
description: Review codebase against CONTRIBUTIONS_BOT.md standards
argument-hint: [scope: all | staged | file/directory paths]
allowed-tools: [Read, Write, Edit, Glob, Grep, "Bash(git:*)", Agent, AskUserQuestion]
---

Check for a standards file in the current working directory. Search in this order:

1. `CONTRIBUTIONS_BOT.md`
2. `CONTRIBUTIONS.md`
3. `CONTRIBUTIONS` (plain text)

Use the first match found. If none exist, inform the user that no contributions/standards file was found in the current directory, suggest creating a `CONTRIBUTIONS_BOT.md`, and stop here.

If a standards file was found:

Determine the review scope from the arguments ($ARGUMENTS):

- If arguments say "all" or "entire" or no arguments provided: ask the user to confirm the scope. Present these options:
  1. **Entire codebase** — audit all source files
  2. **Staged changes** — audit only files staged for commit (`git diff --cached --name-only`)
  3. **Specific files/directories** — audit only named paths

- If arguments say "staged": use staged changes scope
- If arguments are file or directory paths: use those specific paths

Once scope is confirmed, spawn the **contributions-reviewer** agent with:
1. The full contents of the standards file found in Step 1 (read it first)
2. The chosen scope and any relevant file list
3. Instructions to perform the audit and return a structured violation report

After the agent returns its findings:

1. Present the violation report to the user clearly
2. If violations were found, ask: **"Would you like me to apply all fixes now?"**
3. If the user confirms, implement every fix described in the report — apply them all at once using Edit/Write tools. Work through each violation systematically.
4. If the user declines, leave the report for their reference.
