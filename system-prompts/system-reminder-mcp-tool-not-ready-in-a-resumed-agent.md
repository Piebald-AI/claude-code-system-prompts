<!--
name: "System Reminder: MCP tool not ready in a resumed agent"
description: "Tells the resumed agent to make the same tool call again if the MCP connection wasn't ready."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
${TOOL_NAME} wasn't ready, so this call didn't run. Make the same call again.
