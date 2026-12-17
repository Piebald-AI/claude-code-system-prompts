<!--
name: "System Reminder: MCP skill entry recheck failed after a verification refusal"
description: "Explains why an MCP skill failed verification and tells Claude how to recover when the recheck can't fetch its current entry."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "SERVER_NAME"
  - "VERIFICATION_REASON"
  - "IS_REMOTE_SESSION"
-->
The skill "${SKILL_NAME}" from MCP server "${SERVER_NAME}" was not loaded, ${VERIFICATION_REASON}, and asking the server for its current entry failed. ${IS_REMOTE_SESSION?"Try invoking it again.":"Try invoking it again, or reconnect the server from /mcp."}
