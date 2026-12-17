<!--
name: "System Reminder: Question submitted alongside a plan"
description: "Tells the model the question wasn't shown when it submitted the plan in the same message."
ccVersion: "2.1.350"
variables:
  - "PLAN_SUBMISSION_TOOL_NAME"
-->
InputValidationError: This call came in the same message as ${PLAN_SUBMISSION_TOOL_NAME}, so the user was not shown the question. If you still need the answer, ask again in a later message.
