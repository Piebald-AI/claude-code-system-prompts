<!--
name: "System Reminder: File send setting unknown for tool"
description: "Reports that a file wasn't sent because connector file sending couldn't be checked, while calls without files still work."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_TOOL_NAME"
-->
No file was sent: Claude Code cannot tell just now whether sending files to connectors is on. ${FORMATTED_TOOL_NAME} was not called. Tell the user; a call that names a file can be tried again later. Calls that name no file still work.
