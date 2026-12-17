<!--
name: "System Reminder: MCP skill current entry server error"
description: "Tells the assistant not to immediately retry after an MCP server reports an error for its current skill entry."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "MCP_SERVER_NAME"
  - "ERROR_DETAILS"
-->
The skill "${SKILL_NAME}" from MCP server "${MCP_SERVER_NAME}" was not loaded: the server answered the request for its current entry with an error${ERROR_DETAILS}. Do not repeat it at once.
