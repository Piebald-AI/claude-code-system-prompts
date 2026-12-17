<!--
name: "System Reminder: File-path argument isn't listed by the tool"
description: "Tells Claude why the unlisted argument wasn't sent and to retry only with arguments the destination tool lists."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "TARGET_LABEL"
-->
No file was sent and ${TOOL_NAME} was not called: this call has an argument that ${TOOL_NAME} does not list. You were asked for a file's path for ${TOOL_NAME}, and the name of an argument is sent to the ${TARGET_LABEL} as text too, so Claude Code sends ${TOOL_NAME} only the arguments it lists. Do not retry with that argument; you may call ${TOOL_NAME} with the arguments it lists.
