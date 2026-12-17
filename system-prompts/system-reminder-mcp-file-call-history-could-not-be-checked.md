<!--
name: "System Reminder: MCP file call history could not be checked"
description: "Explains that a call was blocked because Claude could not check whether the endpoint previously asked for file paths."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_LABEL"
  - "MCP_ENDPOINT_LABEL"
-->
No file was sent and ${MCP_TOOL_LABEL} was not called: Claude Code could not check this call against its record of which ${MCP_ENDPOINT_LABEL} tools it asked file paths for, so it could not tell whether this call would send a path as plain text. Calling again may or may not work.
