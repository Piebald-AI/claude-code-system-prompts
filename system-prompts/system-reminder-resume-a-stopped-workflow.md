<!--
name: "System Reminder: Resume a stopped workflow"
description: "Tells the model how to resume a stopped Workflow after the user asks."
ccVersion: "2.1.350"
variables:
  - "RESUME_WORKFLOW_CALL"
-->
Resume the stopped workflow by calling: ${RESUME_WORKFLOW_CALL} — agent() calls return cached results up to the first one that failed, no longer matches or never started. The user asked for this after the stop.
