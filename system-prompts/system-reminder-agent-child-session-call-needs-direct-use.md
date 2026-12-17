<!--
name: "System Reminder: Agent child session call needs direct use"
description: "Explains that no session started and tells Claude to use the session-start tool directly or launch locally."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
  - "SESSION_START_TOOL"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
Call ${SESSION_START_TOOL} yourself, or leave out `isolation` to run the agent here.
