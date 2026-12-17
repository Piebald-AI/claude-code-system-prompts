<!--
name: "System Reminder: MCP skill current entry response unusable"
description: "Explains that retrying an unusable MCP skill response won't help until the server is fixed."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "MCP_SERVER_NAME"
-->
The skill "${SKILL_NAME}" from MCP server "${MCP_SERVER_NAME}" was not loaded, because the server's answer about its current entry could not be used. This is a problem with the server; retrying will not help until the server's owner fixes it.
