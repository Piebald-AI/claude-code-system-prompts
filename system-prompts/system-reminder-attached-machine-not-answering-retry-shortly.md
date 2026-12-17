<!--
name: "System Reminder: Attached machine not answering (retry shortly)"
description: "Follows the not-answering notice when the failure is on this session's side rather than the machine not answering, advising Claude to try again shortly or ask the user to check that Claude is open on the machine"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
-->
${REMOTE_MACHINE_NAME} is not answering right now, most often because its Claude is not connected to this session (Claude is not running on ${REMOTE_MACHINE_NAME}, the computer is asleep or offline, or it is reconnecting after another session used it); the call did not run. Try again shortly, or ask the user to check that Claude is open on ${REMOTE_MACHINE_NAME}.
