<!--
name: "System Reminder: Connector tool list not yet available"
description: "Explains why a connector call failed its file-argument check and when another attempt might work."
ccVersion: "2.1.350"
variables:
  - "CONNECTOR_TOOL_DISPLAY_NAME"
  - "CONNECTOR_KIND_LABEL"
-->
No file was sent and ${CONNECTOR_TOOL_DISPLAY_NAME} was not called: this ${CONNECTOR_KIND_LABEL}'s list of tools had not arrived, so Claude Code could not tell whether this call would send a path as plain text. Calling again in a moment may work.
