<!--
name: "System Reminder: Attached machine could not be reached (signed off)"
description: "Follows the could-not-be-reached notice when the machine's Claude said it stopped serving this session, giving the likely causes, asking the user to reopen Claude there with Remote Control on, barring further calls this turn or until a later note says it is reachable, and telling the user what is blocked"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "LAST_HEARD_UTC"
  - "UNREACHABLE_REASON"
  - "USES_COMMAND_BASED_REMOTE_CONTROL_RESTART"
  - "USES_ATTACHED_MACHINES_RETURN_NOTES"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} could not be reached from this session (${LAST_HEARD_UTC ? `last heard from at ${LAST_HEARD_UTC} UTC; ` : ""}${UNREACHABLE_REASON}); the call did not run. Its Claude stopped serving this session by its own word, most often because Claude there was quit, Remote Control or running tools for cloud sessions was turned off on it, or this session was disconnected from that computer; more rarely Claude there stopped offering its tools by itself, and then says why on that computer: ask the user to ${USES_COMMAND_BASED_REMOTE_CONTROL_RESTART ? `start Claude on ${REMOTE_MACHINE_NAME} again by running, in a terminal there and from the same folder, the command that shared it (such as \`claude remote-control --only-plugins <plugin>\`), or by opening the Claude app there with Remote Control on, if the app shared it, and to say when it is back` : `open Claude on ${REMOTE_MACHINE_NAME} again with Remote Control on${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : ", and to say when it is back"}`}. Do not call ${REMOTE_MACHINE_NAME} again ${USES_ATTACHED_MACHINES_RETURN_NOTES ? `until a later attached-machines note says ${REMOTE_MACHINE_NAME} is reachable again, or the user says it is back or asks you to try again` : "in this turn"}: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is blocked.${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : " Check once more only when the user says it is back or asks you to try again."}${USES_COMMAND_BASED_REMOTE_CONTROL_RESTART ? ` If Claude is running there and ${REMOTE_MACHINE_NAME} still does not answer, the link does not come back by itself: its folder has to be asked for again, and the user has to allow it.` : ""}
