<!--
name: "System Reminder: File-send call has an unlisted argument"
description: "Explains why a checked call that asks for a file's path can't set an argument absent from the current tool listing."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "RECEIVER_LABEL"
-->
No file was sent and ${TOOL_NAME} was not called: Claude Code asked for a file's path for ${TOOL_NAME}, and this call sets an argument that ${TOOL_NAME} does not list. The name of an argument goes to the ${RECEIVER_LABEL} as text too.
