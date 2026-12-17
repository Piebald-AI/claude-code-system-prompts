<!--
name: "System Reminder: MCP server no longer declares skills"
description: "Explains why a previously listed skill won't load when the server no longer declares skill support."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "MCP_SERVER_NAME"
  - "IS_REMOTE_SESSION"
-->
The skill "${SKILL_NAME}" from MCP server "${MCP_SERVER_NAME}" was not loaded, because the server no longer declares that it serves skills. ${IS_REMOTE_SESSION?"Start a new task or chat to refresh its skills.":"Reconnect the server from /mcp to refresh its skills."}
