<!--
name: "System Reminder: MCP file send server elicitation after delivery"
description: "Warns that the server received the files but asked a question before completing the call."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "DELIVERED_FILES_LABEL"
-->
${MCP_TOOL_NAME} received ${DELIVERED_FILES_LABEL} but did not finish: it asked for something else first, which Claude Code does not answer. Tell the user before sending again.
