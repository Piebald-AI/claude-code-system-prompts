<!--
name: "System Reminder: MCP file can't go in a header argument"
description: "Refuses a file sent through an argument copied into an MCP request header and explains when the tool can still be called."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "HEADER_ARGUMENT_NAME"
-->
No file was sent and ${TOOL_NAME} was not called: ${TOOL_NAME}'s schema has an argument copied into a request header (x-mcp-header), and Claude Code sets no such header on a call that holds a file, so the argument ${HEADER_ARGUMENT_NAME} cannot carry a file. Do not retry with that argument set. Tell the user; the server's maker has to change this. A call that leaves that argument out is still sent.
