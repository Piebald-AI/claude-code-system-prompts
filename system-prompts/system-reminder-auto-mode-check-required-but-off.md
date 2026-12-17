<!--
name: "System Reminder: Auto-mode check required but off"
description: "Explains why a call requiring auto mode's check didn't run and tells the model not to reroute the action through another tool."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
${TOOL_NAME} was not run: it needs auto mode's check, which is off for this call. Don't try another tool. Say that you can't take this action here for now.
