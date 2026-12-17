<!--
name: "System Reminder: MCP tool unavailable after listing timeout"
description: "Tells Claude to try once more later in the turn when listing a connected MCP server's tools timed out."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_TOOL_NAME"
  - "MCP_SERVER_NAME"
-->
<tool_use_error>Error: No such tool available: ${REQUESTED_TOOL_NAME}. Its MCP server '${MCP_SERVER_NAME}' is connected, but listing its tools timed out, so this tool isn't available yet. If the task depends on it, try once more later in this turn, and tell the user if that fails too.</tool_use_error>
