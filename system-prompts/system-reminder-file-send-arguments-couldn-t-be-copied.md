<!--
name: "System Reminder: File send arguments couldn't be copied"
description: "Tells the assistant to simplify deeply nested or numerous arguments when a connector's file call couldn't be checked."
ccVersion: "2.1.350"
variables:
  - "TOOL_NOT_RUN_NOTE"
  - "CONNECTOR_LABEL"
-->
${TOOL_NOT_RUN_NOTE} Claude Code could not make a copy of this call's arguments, and it calls ${CONNECTOR_LABEL}'s tool that takes files only with arguments it has copied and checked. Arguments that hold very many values, or lists and objects nested very deeply, cannot be copied: make the call with fewer or flatter ones. If these are neither, this is a bug in Claude Code that the user cannot fix.
