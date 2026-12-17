<!--
name: "System Reminder: Code mode auto-mode workflow creation refusal"
description: "Explains why code can't start a workflow outside the auto-mode review of that code."
ccVersion: "2.1.350"
variables:
  - "WORKFLOW_TOOL_NAME"
  - "IS_SCRIPT_INNER_CALL"
-->
This ${WORKFLOW_TOOL_NAME} call was NOT run. Auto mode checks each piece of code as a whole before it starts, and that check does not cover this call. Your code can't start a workflow outside that check, because auto mode can't read what the code gives the workflow. This is not a judgment that the workflow is unsafe. ${IS_SCRIPT_INNER_CALL?"Tell the user that they can leave auto mode with Shift+Tab, for example for Manual mode, and then ask you to try again.":"You can send this step again in a new piece of code, which gets a check of its own."}
