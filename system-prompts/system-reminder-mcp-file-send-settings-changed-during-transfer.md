<!--
name: "System Reminder: MCP file send settings changed during transfer"
description: "Reports that the session lost permission while the transfer was pending."
ccVersion: "2.1.350"
variables:
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: while the call was under way, sending files to MCP servers was turned off, or Claude Code could no longer confirm that it is on. ${TOOL_NOT_RUN_NOTE} Tell the user; the call can be tried again later.
