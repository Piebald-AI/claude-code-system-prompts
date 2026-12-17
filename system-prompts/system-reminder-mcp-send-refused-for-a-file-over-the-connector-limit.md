<!--
name: "System Reminder: MCP send refused for a file over the connector limit"
description: "Explains which connector limit stopped a file send and why the send can’t be retried another way."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_FILE_PATH"
  - "FORMATTED_BYTE_LIMIT"
  - "CONNECTOR_NAME"
  - "FILE_SEND_POLICY_NOTE"
-->
Cannot send ${FORMATTED_FILE_PATH}: Claude Code sends at most ${FORMATTED_BYTE_LIMIT} to ${CONNECTOR_NAME} in one call, and this file is larger. There is no other way to send it. ${FILE_SEND_POLICY_NOTE}
