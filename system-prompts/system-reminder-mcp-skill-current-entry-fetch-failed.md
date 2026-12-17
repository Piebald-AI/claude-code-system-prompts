<!--
name: "System Reminder: MCP skill current entry fetch failed"
description: "Tells the assistant how to recover when asking an MCP server for its skill entry fails without a server error code."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "MCP_SERVER_NAME"
  - "ERROR_DETAILS"
  - "IS_REMOTE_SESSION"
-->
The skill "${SKILL_NAME}" from MCP server "${MCP_SERVER_NAME}" was not loaded, because asking the server for its current entry failed${ERROR_DETAILS}. ${IS_REMOTE_SESSION?"Try invoking it again.":"Try invoking it again, or reconnect the server from /mcp."}
