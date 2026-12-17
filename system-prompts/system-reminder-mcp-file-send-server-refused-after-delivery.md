<!--
name: "System Reminder: MCP file send server refused after delivery"
description: "Warns that a refusing server might still hold the submitted files."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "DELIVERED_FILES_LABEL"
-->
The server behind ${MCP_TOOL_NAME} refused the call, so ${MCP_TOOL_NAME} most likely did not run. The server may hold ${DELIVERED_FILES_LABEL}. Tell the user before sending again.
