<!--
name: "System Reminder: MCP connector tool list missing for a file call"
description: "Explains why a file call can't proceed without a usable list of the connector's tools."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "CONNECTOR_KIND"
-->
No file was sent and ${MCP_TOOL_NAME} was not called: Claude Code asked the model for a file's path for a tool of this ${CONNECTOR_KIND} but has no list of this ${CONNECTOR_KIND}'s tools that shows any tool, and this call's tool name is not one it can check without one. Calling again may or may not work: reconnecting the ${CONNECTOR_KIND} lists its tools again (in a terminal: /mcp).
