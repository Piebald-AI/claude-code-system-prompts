<!--
name: "System Reminder: MCP file send interrupted after send"
description: "Warns that a call already went out and might have run before interruption."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
-->
Sending files was interrupted after the call went, so it is not known whether ${MCP_TOOL_NAME} received them or ran. Tell the user.
