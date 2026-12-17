<!--
name: "System Reminder: Agent child session model can't run in auto mode"
description: "Explains why a requested model can't run in a new child session in auto mode."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
  - "REQUESTED_MODEL"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
This session is in auto mode, and ${REQUESTED_MODEL} cannot run in it. Name a model that can, or leave out `isolation` to run the agent here.
