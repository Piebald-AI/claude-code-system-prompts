<!--
name: "System Reminder: MCP skill verification reply unusable"
description: "Tells Claude the server returned an unusable verification reply and retrying won't help until the server's owner fixes it."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "SERVER_NAME"
  - "VERIFICATION_REASON"
-->
The skill "${SKILL_NAME}" from MCP server "${SERVER_NAME}" was not loaded, ${VERIFICATION_REASON}, and the server's answer about its current entry could not be used. This is a problem with the server; retrying will not help until the server's owner fixes it.
