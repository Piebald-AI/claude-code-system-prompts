<!--
name: "System Reminder: Claude in Chrome setup stopped by a permission-mode change"
description: "Explains that changing permission mode during setup prevented Chrome tools from being enabled."
ccVersion: "2.1.350"
-->
Browser tools were not enabled: the session switched to a mode that auto-allows tool calls without prompts (bypass permissions) while setup was in progress, and Claude in Chrome is not wired into that configuration. Continue the task without browser tools (WebSearch, and WebFetch or the web-fetch agent, cover read-only web content), or ask the user to perform browser steps manually. To use browser tools, the user can restart Claude Code with claude --chrome (add --resume to pick this conversation back up), leaving bypass permissions off.
