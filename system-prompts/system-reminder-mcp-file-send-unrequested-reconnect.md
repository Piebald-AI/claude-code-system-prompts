<!--
name: "System Reminder: MCP file send unrequested reconnect"
description: "Asks the user to reconnect a server whose instance changed without their request."
ccVersion: "2.1.350"
variables:
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: Claude Code reconnected to this MCP server without anyone asking, so it can't tell whether the same program is answering. ${TOOL_NOT_RUN_NOTE} Tell the user to reconnect it in /mcp, then send again.
