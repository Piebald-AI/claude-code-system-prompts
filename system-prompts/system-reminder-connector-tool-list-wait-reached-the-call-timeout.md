<!--
name: "System Reminder: Connector tool-list wait reached the call timeout"
description: "Explains why a connector call failed its file-argument check and when another attempt might work."
ccVersion: "2.1.350"
variables:
  - "CONNECTOR_TOOL_DISPLAY_NAME"
  - "CONNECTOR_KIND_LABEL"
-->
No file was sent and ${CONNECTOR_TOOL_DISPLAY_NAME} was not called: Claude Code waited for this ${CONNECTOR_KIND_LABEL}'s list of tools so that it could check this call, and that wait used up the call's timeout. Calling again in a moment may work.
