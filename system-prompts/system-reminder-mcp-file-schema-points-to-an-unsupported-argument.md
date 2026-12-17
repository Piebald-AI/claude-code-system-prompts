<!--
name: "System Reminder: MCP file schema points to an unsupported argument"
description: "Refuses the call with that argument set and explains that the call can proceed if it leaves the argument out."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "SCHEMA_OWNER_LABEL"
  - "SCHEMA_ARGUMENT_NAME"
  - "SCHEMA_MAKER"
-->
No file was sent and ${TOOL_NAME} was not called: ${SCHEMA_OWNER_LABEL}'s schema asks for a file in a form Claude Code cannot send, and the argument ${SCHEMA_ARGUMENT_NAME} may carry one. Do not retry with that argument set. Tell the user; ${SCHEMA_MAKER} has to change this. A call that leaves it out is still sent.
