<!--
name: "System Reminder: MCP sign-in needs an attached terminal"
description: "Tells Claude to ask the user to attach to the background session and sign in there before retrying."
ccVersion: "2.1.350"
variables:
  - "DISPLAYED_MCP_SERVER_NAME"
-->
Can't start a sign-in to MCP server ${DISPLAYED_MCP_SERVER_NAME} while no terminal is attached to this background session. Ask the user to attach to this session and run /mcp, and do not retry until they have.
