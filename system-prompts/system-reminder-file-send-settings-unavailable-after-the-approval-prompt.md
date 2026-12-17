<!--
name: "System Reminder: File send settings unavailable after the approval prompt"
description: "Tells the assistant the file wasn't sent when MCP file sending was off or couldn't be checked after the prompt appeared."
ccVersion: "2.1.350"
variables:
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: since the approval prompt was shown, sending files to MCP servers is off, or Claude Code cannot confirm just now that it is on. Tell the user; a call that names a file can be tried again later. ${TOOL_NOT_RUN_NOTE}
