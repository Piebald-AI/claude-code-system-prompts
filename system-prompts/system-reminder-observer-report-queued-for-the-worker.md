<!--
name: "System Reminder: Observer report queued for the worker"
description: "Queues a report for the watched worker and identifies who gets it if that worker stops before reading it."
ccVersion: "2.1.350"
variables:
  - "WATCHED_WORKER_NAME"
  - "FALLBACK_REPORT_TARGET_NAME"
-->
Report queued for the worker you observe ("${WATCHED_WORKER_NAME}"). If it stops running before it reads the report, "${FALLBACK_REPORT_TARGET_NAME}" gets it instead.
