<!--
name: "System Reminder: Agent child session deferred by a hook"
description: "Explains why a hook-deferred launch can't run from Agent and suggests running the agent here instead."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
  - "SESSION_START_TOOL"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
A hook deferred ${SESSION_START_TOOL}, and a call made from Agent cannot wait for it. Leave out `isolation` to run the agent here, or tell the user.
