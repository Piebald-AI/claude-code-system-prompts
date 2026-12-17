<!--
name: "System Reminder: Agent model can't run in a cloud session"
description: "Explains when the model requested for an Agent launch can't run in a cloud session."
ccVersion: "2.1.350"
variables:
  - "CLOUD_SESSION_PREFIX"
  - "REQUESTED_MODEL"
-->
No ${CLOUD_SESSION_PREFIX}session was started for this task, and the task did not run here instead.
${REQUESTED_MODEL} can't run in a cloud session. Name another model.
Leave out `isolation` to run the agent here.
