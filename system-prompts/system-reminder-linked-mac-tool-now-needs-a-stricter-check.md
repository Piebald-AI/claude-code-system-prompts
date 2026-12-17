<!--
name: "System Reminder: Linked Mac tool now needs a stricter check"
description: "Explains why a tool call didn't run after the linked Mac announced stricter requirements for that tool."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "IS_SUBAGENT"
-->
${TOOL_NAME} did not run: it needs a stricter check than this call was given. ${IS_SUBAGENT ? "Only the main conversation can call it now." : "Call it again."}
