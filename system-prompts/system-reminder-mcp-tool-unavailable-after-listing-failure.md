<!--
name: "System Reminder: MCP tool unavailable after listing failure"
description: "Explains that the MCP server connected but couldn't list tools and tells Claude when to inform the user."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_TOOL_NAME"
  - "MCP_SERVER_NAME"
-->
<tool_use_error>Error: No such tool available: ${REQUESTED_TOOL_NAME}. Its MCP server '${MCP_SERVER_NAME}' is connected, but listing its tools failed, so this tool isn't available. Continue without it, and tell the user if the task depends on it.</tool_use_error>
