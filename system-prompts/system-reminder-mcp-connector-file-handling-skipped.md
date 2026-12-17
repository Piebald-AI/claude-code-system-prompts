<!--
name: "System Reminder: MCP connector file handling skipped"
description: "Refuses a call that would forward a local-file argument without processing it."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "FORMATTED_ARGUMENT_NAME"
  - "CONNECTOR_KIND"
-->
No file was sent and ${MCP_TOOL_NAME} was not called: its argument ${FORMATTED_ARGUMENT_NAME} takes a file, but this call skips the tool's file handling and would have passed that argument straight to the ${CONNECTOR_KIND}.
