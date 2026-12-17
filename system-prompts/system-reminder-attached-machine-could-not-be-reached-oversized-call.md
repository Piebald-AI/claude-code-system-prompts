<!--
name: "System Reminder: Attached machine could not be reached (oversized call)"
description: "Follows the could-not-be-reached notice when the failure is on this session's side rather than the machine not answering, asking the user to check that Claude is running and still connected on the machine and noting that a call too large to deliver will not succeed on a retry"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "LAST_HEARD_UTC"
  - "UNREACHABLE_REASON"
-->
${REMOTE_MACHINE_NAME} could not be reached from this session (${LAST_HEARD_UTC ? `last heard from at ${LAST_HEARD_UTC} UTC; ` : ""}${UNREACHABLE_REASON}); the call did not run. If Claude is not running on ${REMOTE_MACHINE_NAME}, or is no longer connected to this session, ask the user to check it; a call that was too large to deliver will not succeed on a retry.
