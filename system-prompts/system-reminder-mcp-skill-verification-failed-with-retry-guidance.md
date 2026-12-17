<!--
name: "System Reminder: MCP skill verification failed with retry guidance"
description: "Explains a skill verification refusal that allows another attempt and mentions reconnecting only in a local session."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "SERVER_NAME"
  - "VERIFICATION_REASON"
  - "IS_REMOTE_SESSION"
-->
The skill "${SKILL_NAME}" from MCP server "${SERVER_NAME}" was not loaded, ${VERIFICATION_REASON}. ${IS_REMOTE_SESSION?"Try invoking it again.":"Try invoking it again, or reconnect the server from /mcp."}
