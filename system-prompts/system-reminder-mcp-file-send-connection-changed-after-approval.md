<!--
name: "System Reminder: MCP file send connection changed after approval"
description: "Requests a new approval when the checked connection changes after permission was granted."
ccVersion: "2.1.350"
variables:
  - "TOOL_NOT_RUN_NOTE"
-->
No file was sent: the connection to this MCP server changed after the approval prompt was shown, so it is not the server the user approved, or it no longer takes these files. ${TOOL_NOT_RUN_NOTE} Tell the user; ask them before sending again.
