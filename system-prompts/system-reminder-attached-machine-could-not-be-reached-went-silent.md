<!--
name: "System Reminder: Attached machine could not be reached (went silent)"
description: "Follows the could-not-be-reached notice when the machine went silent after last being heard from, saying Claude there most likely closed or lost its connection or the computer slept or went offline, asking the user to reopen Claude there with the computer awake and online, barring further calls this turn or until a later note says it is reachable, and telling the user what is blocked"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "LAST_HEARD_UTC"
  - "UNREACHABLE_REASON"
  - "USES_COMMAND_BASED_REMOTE_CONTROL_RESTART"
  - "USES_ATTACHED_MACHINES_RETURN_NOTES"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} could not be reached from this session (${LAST_HEARD_UTC ? `last heard from at ${LAST_HEARD_UTC} UTC; ` : ""}${UNREACHABLE_REASON}); the call did not run. Most likely Claude on ${REMOTE_MACHINE_NAME} is no longer running (${USES_COMMAND_BASED_REMOTE_CONTROL_RESTART ? "its terminal, its SSH session, or the app" : "the app"} was closed, say) or lost its connection, or the computer went to sleep or offline: ask the user to ${USES_COMMAND_BASED_REMOTE_CONTROL_RESTART ? `check that ${REMOTE_MACHINE_NAME} is awake and online, to start Claude there again if it is no longer running, by running, in a terminal there and from the same folder, the command that shared it (such as \`claude remote-control --only-plugins <plugin>\`), or by opening the Claude app there with Remote Control on, if the app shared it, and to say when it is back` : `open Claude on ${REMOTE_MACHINE_NAME} again with the computer awake and online${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : ", and to say when it is back"}`}. Do not call ${REMOTE_MACHINE_NAME} again ${USES_ATTACHED_MACHINES_RETURN_NOTES ? `until a later attached-machines note says ${REMOTE_MACHINE_NAME} is reachable again, or the user says it is back or asks you to try again` : "in this turn"}: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is blocked.${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : " Check once more only when the user says it is back or asks you to try again."}${USES_COMMAND_BASED_REMOTE_CONTROL_RESTART ? ` If Claude is running there and ${REMOTE_MACHINE_NAME} still does not answer, the link does not come back by itself: its folder has to be asked for again, and the user has to allow it.` : ""}
