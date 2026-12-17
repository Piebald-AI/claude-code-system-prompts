<!--
name: "System Reminder: Direct MCP call cannot upload a file"
description: "Explains that a direct connector call would send a file argument as plain text and tells Claude to leave it out."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_LABEL"
  - "FILE_ARGUMENT"
  - "MCP_ENDPOINT_LABEL"
-->
No file was sent and ${MCP_TOOL_LABEL} was not called: its argument ${FILE_ARGUMENT} takes a file, and this call would have gone straight to the ${MCP_ENDPOINT_LABEL}, which would have received what is written there as plain text and not a file. Leave that argument out: a call made this way cannot have a file uploaded for it.
