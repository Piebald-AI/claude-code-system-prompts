<!--
name: "System Reminder: Resume a failed workflow"
description: "Tells the model how to resume a failed Workflow and when to fix its script first."
ccVersion: "2.1.350"
variables:
  - "RESUME_WORKFLOW_CALL"
  - "WITHHOLD_SCRIPT_FROM_SDK_EVENTS"
-->
Resume the failed workflow by calling: ${RESUME_WORKFLOW_CALL} — agent() calls return cached results up to the first one that failed, no longer matches or never started.${WITHHOLD_SCRIPT_FROM_SDK_EVENTS?"":" If an error in its script ended it, fix the script file first."}
