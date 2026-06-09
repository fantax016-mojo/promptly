---
name: antigravity
description: Guidelines and procedures for executing terminal commands and managing permission policies in Google Antigravity IDE.
---

# Antigravity IDE Command Execution Skill

This skill assists the agent in executing terminal commands and managing permission policies in the Google Antigravity IDE environment.

## When to Use This Skill
- Before executing terminal commands.
- When resolving permission-denied errors.
- When configuring command execution policies.

## Guidelines and Procedures

1. **Check the Allowed List**: Before executing any command, verify if it is listed in [software-developer-allowed-list.json](../../tools/software-developer-allowed-list.json).
2. **Handle Permission Denials**: If a command execution fails with a permission error:
   - Request the narrowest possible permission scope using `ask_permission` (e.g., target specific commands or files).
   - If the user denies or requests a broader adjustment, direct them to global settings in `~/.gemini/antigravity-cli/settings.json`.
3. **Minimize Token Usage**: Design commands to be brief and direct to minimize token usage during execution.
