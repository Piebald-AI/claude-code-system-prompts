<!--
name: "System Reminder: Background workflow status"
description: "Distinguishes a paused workflow from one that's still running and includes the run ID and script path when available."
ccVersion: "2.1.350"
variables:
  - "TASK_CONTEXT_PREFIX"
  - "WORKFLOW_IS_PAUSED"
  - "WORKFLOW_TASK_ID"
  - "ESCAPED_WORKFLOW_DESCRIPTION"
  - "HAS_WORKFLOW_RUN_ID_AND_SCRIPT_PATH"
  - "WORKFLOW_RUN_ID"
  - "WORKFLOW_SCRIPT_PATH"
-->
${TASK_CONTEXT_PREFIX}${WORKFLOW_IS_PAUSED?`Background workflow ${WORKFLOW_TASK_ID} ("${ESCAPED_WORKFLOW_DESCRIPTION}") is paused. It is not running, and no result follows until it is resumed. The user can resume it from /workflows. Resume it only if the user asks.`:`Background workflow ${WORKFLOW_TASK_ID} ("${ESCAPED_WORKFLOW_DESCRIPTION}") is still running. Do not start it again. You will be notified when it ends.`}${HAS_WORKFLOW_RUN_ID_AND_SCRIPT_PATH?` Its run ID is ${WORKFLOW_RUN_ID} and its script file is ${WORKFLOW_SCRIPT_PATH}.`:""}
