<!--
name: "System Reminder: MCP file send uncertain delivery after failure"
description: "Warns against resending files after a failure when the delivery outcome is unknown."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
-->
The call to ${MCP_TOOL_NAME} failed, and it is not known whether the server received this call's files or ran the tool. Claude Code does not send a call with files a second time. Tell the user, and do not send them again unless they ask.
