<!--
name: "System Reminder: MCP file send unsupported feature after delivery"
description: "Warns that a server missing an expected call feature may still have received the files."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "DELIVERED_FILES_LABEL"
-->
The server behind ${MCP_TOOL_NAME} refused the call because it needs a feature Claude Code did not offer on this call, so ${MCP_TOOL_NAME} most likely did not run. The server may hold ${DELIVERED_FILES_LABEL}. Tell the user before sending again.
