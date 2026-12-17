<!--
name: "System Reminder: Agent child session can't get auto mode"
description: "Explains why Agent can't start a new session in auto mode and gives the local retry option."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
This session is in auto mode, which a new session cannot get right now. Leave out `isolation` to run the agent here.
