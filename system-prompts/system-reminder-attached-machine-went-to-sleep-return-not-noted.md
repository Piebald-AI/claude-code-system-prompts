<!--
name: "System Reminder: Attached machine went to sleep (return not noted)"
description: "Follows the went-to-sleep notice when the session is not tracking the machine's return, barring calls this turn, telling the user what is paused, and allowing one recheck only when the user says it is back, followed by a check of what the command did"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "WAS_COMMAND_RUNNING"
  - "WITHDREW_COMMAND_REQUEST"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} went to sleep ${WAS_COMMAND_RUNNING ? "while this command was running" : "after this command was sent to it"} (it said so itself). ${WITHDREW_COMMAND_REQUEST ? `This session has stopped waiting for it and withdrew its request: the command will be stopped when ${REMOTE_MACHINE_NAME} wakes, and may have partly run. Do not repeat it without checking.` : "The command was not cancelled: it is paused with the machine and will most likely continue when it wakes; what it had already done stays done. This session has stopped waiting for it. Do not repeat it, here or there."} Do not call ${REMOTE_MACHINE_NAME} again in this turn: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is paused. Check once more only when the user says it is back or asks you to try again, and then check what this command did before sending anything else to ${REMOTE_MACHINE_NAME}.
