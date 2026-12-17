<!--
name: "System Reminder: MCP skill verification needs a server fix"
description: "Tells Claude not to retry a skill verification failure until the server is fixed."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "SERVER_NAME"
  - "VERIFICATION_REASON"
-->
The skill "${SKILL_NAME}" from MCP server "${SERVER_NAME}" was not loaded, ${VERIFICATION_REASON}. This is a problem with the server; retrying will not help until the server's owner fixes it.
