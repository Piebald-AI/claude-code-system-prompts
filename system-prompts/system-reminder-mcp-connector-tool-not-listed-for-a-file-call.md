<!--
name: "System Reminder: MCP connector tool not listed for a file call"
description: "Stops a local-file call when the connector's list doesn't contain the named tool."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "CONNECTOR_KIND"
-->
No file was sent and ${MCP_TOOL_NAME} was not called: Claude Code asked the model for a file's path for a tool of this ${CONNECTOR_KIND}, and its list of this ${CONNECTOR_KIND}'s tools has no tool under the exact name this call gave (it is shown here as Claude Code would show it), so it could not tell what this call would send. Check the name the call gave; if it is right, reconnecting the ${CONNECTOR_KIND} lists its tools again (in a terminal: /mcp), and the list may then hold such a tool.
