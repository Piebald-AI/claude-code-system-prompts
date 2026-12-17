<!--
name: "System Reminder: Observer report for a worker that wasn't running"
description: "Explains why an observer report reached its fallback reader when the worker wasn't running to read it."
ccVersion: "2.1.350"
variables:
  - "OBSERVED_WORKER_LABEL"
  - "OBSERVER_REPORT"
-->
(observing worker ${OBSERVED_WORKER_LABEL})
(That worker had ended, or was waiting for a helper or command of its own to finish, when this report was made.)
${OBSERVER_REPORT}
