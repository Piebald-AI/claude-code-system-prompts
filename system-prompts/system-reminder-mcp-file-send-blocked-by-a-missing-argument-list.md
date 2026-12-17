<!--
name: "System Reminder: MCP file send blocked by a missing argument list"
description: "Explains why a file wasn't sent when the connector's current tool schema couldn't be checked and how reconnecting may help."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "MCP_SERVER_NAME"
-->
No file was sent and ${MCP_TOOL_NAME} was not called: Claude Code asked the model for a file's path for ${MCP_TOOL_NAME} but does not have ${MCP_TOOL_NAME}'s current list of arguments, so it could not check that no path is written as an argument's name. Calling again may or may not work: reconnecting the ${MCP_SERVER_NAME} lists its tools again (in a terminal: /mcp), and the call then passes only if ${MCP_TOOL_NAME} lists every argument the call sets.
