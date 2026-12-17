<!--
name: "System Reminder: MCP file schema doesn't identify an argument"
description: "Refuses an MCP call when the receiver asks for a file in an unsupported form and the file argument can't be identified."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "SCHEMA_OWNER_LABEL"
  - "SCHEMA_MAKER"
-->
${TOOL_NAME} was not called: ${SCHEMA_OWNER_LABEL}'s schema asks for a file in a form Claude Code cannot send, and Claude Code cannot tell which argument would carry it, so it sends no call of this tool. Do not retry. Tell the user; ${SCHEMA_MAKER} has to change this.
