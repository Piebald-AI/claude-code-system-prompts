<!--
name: "System Reminder: Plan submitted alongside a question"
description: "Explains that the user didn't see the plan because the question tool was used in the same turn."
ccVersion: "2.1.350"
variables:
  - "QUESTION_TOOL_NAME"
-->
This call came in the same message as ${QUESTION_TOOL_NAME}, so the user was not shown the plan. Once the question is settled, update the plan if needed and call this tool in a later message.
