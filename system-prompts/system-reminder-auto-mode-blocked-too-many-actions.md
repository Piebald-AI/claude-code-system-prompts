<!--
name: "System Reminder: Auto mode blocked too many actions"
description: "Asks the model to report what it couldn't do after auto mode stopped a tool call."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
${TOOL_NAME} was not run: auto mode has blocked too many actions. Tell the user what you could not do.
