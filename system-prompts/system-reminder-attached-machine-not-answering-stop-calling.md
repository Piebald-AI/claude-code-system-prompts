<!--
name: "System Reminder: Attached machine not answering (stop calling)"
description: "Follows the not-answering notice when the machine itself is not answering, barring further calls this turn, telling the user what is blocked and that opening Claude there with the computer awake and online brings it back, and allowing one recheck only when the user says it is back"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} is not answering right now, most often because its Claude is not connected to this session (Claude is not running on ${REMOTE_MACHINE_NAME}, the computer is asleep or offline, or it is reconnecting after another session used it); the call did not run. Do not call ${REMOTE_MACHINE_NAME} again in this turn: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is blocked and that opening Claude on ${REMOTE_MACHINE_NAME}, with the computer awake and online, is what brings it back. Check once more only when the user says it is back or asks you to try again.
