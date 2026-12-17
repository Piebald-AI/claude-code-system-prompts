<!--
name: "System Reminder: Attached machine went to sleep (return noted)"
description: "Follows the went-to-sleep notice when the session is tracking the machine's return, barring calls until a later note or the user reports it back, then requiring a check of what the command did and telling the user what is paused"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "WAS_COMMAND_RUNNING"
  - "WITHDREW_COMMAND_REQUEST"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} went to sleep ${WAS_COMMAND_RUNNING ? "while this command was running" : "after this command was sent to it"} (it said so itself). ${WITHDREW_COMMAND_REQUEST ? `This session has stopped waiting for it and withdrew its request: the command will be stopped when ${REMOTE_MACHINE_NAME} wakes, and may have partly run. Do not repeat it without checking.` : "The command was not cancelled: it is paused with the machine and will most likely continue when it wakes; what it had already done stays done. This session has stopped waiting for it. Do not repeat it, here or there."} Do not call ${REMOTE_MACHINE_NAME} again until a later attached-machines note says ${REMOTE_MACHINE_NAME} is reachable again, or the user says it is back or asks you to try again; then check what this command did before sending anything else to ${REMOTE_MACHINE_NAME}. Meanwhile ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is paused.
