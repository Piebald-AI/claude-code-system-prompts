<!--
name: "System Reminder: Duplicate background tool call"
description: "Returns the ID of the already running task so the assistant doesn't do the work twice."
ccVersion: "2.1.350"
variables:
  - "BACKGROUND_TASK_ID"
-->
This call did not run. The same call is still running in the background as task ${BACKGROUND_TASK_ID}, and a second one could do the work twice.
