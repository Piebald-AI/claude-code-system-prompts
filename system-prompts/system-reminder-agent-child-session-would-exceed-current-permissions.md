<!--
name: "System Reminder: Agent child session would exceed current permissions"
description: "Explains that Agent did not launch a child session or run the task locally, and gives the local retry option."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
A new session would take steps that this one may not take now. Leave out `isolation` to run the agent here.
