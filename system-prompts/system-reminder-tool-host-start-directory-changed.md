<!--
name: "System Reminder: Tool host start directory changed"
description: "Reports that a hosted tool didn't run because a hook and approval used different directories, or the original directory went away."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "DIRECTORY_REFUSAL_REASON"
  - "CURRENT_DIRECTORY"
-->
${TOOL_NAME} was not run: ${DIRECTORY_REFUSAL_REASON}. A new call starts in ${CURRENT_DIRECTORY}. Check that it still does what you mean there, then send it again.
