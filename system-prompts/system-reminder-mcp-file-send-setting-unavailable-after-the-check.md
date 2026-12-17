<!--
name: "System Reminder: MCP file send setting unavailable after the check"
description: "Explains why the earlier file check no longer allows the send and whether it may be retried."
ccVersion: "2.1.350"
variables:
  - "MCP_SERVER_KIND_LABEL"
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: since this call was checked, Claude Code can no longer tell whether sending files to ${MCP_SERVER_KIND_LABEL} is on. Tell the user; the call can be tried again later. ${TOOL_NOT_RUN_NOTE}
