<!--
name: "System Reminder: MCP file send file changed after approval"
description: "Asks for approval again if the local file changed before sending."
ccVersion: "2.1.350"
variables:
  - "DISPLAYED_FILE_PATH_OR_LABEL"
  - "TOOL_NOT_RUN_NOTE"
-->
${DISPLAYED_FILE_PATH_OR_LABEL} changed after the user approved sending it, so it was not sent. ${TOOL_NOT_RUN_NOTE} The user approved the file as it was: ask them before sending it as it is now.
