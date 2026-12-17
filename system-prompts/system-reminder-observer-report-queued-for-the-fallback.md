<!--
name: "System Reminder: Observer report queued for the fallback"
description: "Explains that the fallback got a report about a worker that's no longer running."
ccVersion: "2.1.350"
variables:
  - "WATCHED_WORKER_NAME"
  - "FALLBACK_REPORT_TARGET_NAME"
-->
The worker you observe ("${WATCHED_WORKER_NAME}") is not running now. Report queued for "${FALLBACK_REPORT_TARGET_NAME}" instead, marked as about that worker.
