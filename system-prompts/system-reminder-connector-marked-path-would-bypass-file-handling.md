<!--
name: "System Reminder: Connector marked path would bypass file handling"
description: "Refuses a connector call that would send a requested file path as ordinary text."
ccVersion: "2.1.350"
variables:
  - "CONNECTOR_TOOL_DISPLAY_NAME"
  - "FORMATTED_ARGUMENT_NAME"
  - "CONNECTOR_KIND_LABEL"
-->
No file was sent and ${CONNECTOR_TOOL_DISPLAY_NAME} was not called: Claude Code asked the model for a file's path in ${FORMATTED_ARGUMENT_NAME}, but this call skips the tool's file handling and would have passed that argument straight to the ${CONNECTOR_KIND_LABEL}.
