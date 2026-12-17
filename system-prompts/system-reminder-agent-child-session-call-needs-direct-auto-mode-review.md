<!--
name: "System Reminder: Agent child session call needs direct auto mode review"
description: "Tells Claude to call the session-start tool directly for review, or run the agent here instead."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
  - "SESSION_START_TOOL"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
Auto mode cannot judge a call made from Agent here. Call ${SESSION_START_TOOL} yourself to have it judged, or leave out `isolation` to run the agent here.
