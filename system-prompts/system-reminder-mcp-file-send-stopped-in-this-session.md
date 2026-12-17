<!--
name: "System Reminder: MCP file send stopped in this session"
description: "Explains why the earlier file check no longer allows the send and whether it may be retried."
ccVersion: "2.1.350"
variables:
  - "MCP_SERVER_KIND_LABEL"
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: Claude Code stopped sending files to ${MCP_SERVER_KIND_LABEL} in this session after this call was checked. Tell the user; do not retry. ${TOOL_NOT_RUN_NOTE}
