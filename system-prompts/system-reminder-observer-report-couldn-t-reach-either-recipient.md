<!--
name: "System Reminder: Observer report couldn't reach either recipient"
description: "Tells the observer that neither the stopped worker nor the fallback could receive the report."
ccVersion: "2.1.350"
variables:
  - "WATCHED_WORKER_NAME"
  - "FALLBACK_REPORT_TARGET_NAME"
-->
The worker you observe ("${WATCHED_WORKER_NAME}") is not running now, and the report could not be given to "${FALLBACK_REPORT_TARGET_NAME}" either. It was not delivered; do not send it again.
