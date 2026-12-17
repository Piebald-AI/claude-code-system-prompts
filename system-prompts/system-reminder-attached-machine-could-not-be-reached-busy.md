<!--
name: "System Reminder: Attached machine could not be reached (busy)"
description: "Follows the could-not-be-reached notice when the machine last said it was busy running a command and could not hear this session, blaming the connection rather than Claude or the computer, asking the user to check that computer's network without quitting Claude there, barring further calls this turn or until a later note says it is reachable, and telling the user what is blocked"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "LAST_HEARD_UTC"
  - "UNREACHABLE_REASON"
  - "USES_ATTACHED_MACHINES_RETURN_NOTES"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} could not be reached from this session (${LAST_HEARD_UTC ? `last heard from at ${LAST_HEARD_UTC} UTC; ` : ""}${UNREACHABLE_REASON}); the call did not run. The last thing heard from it was its word that it was busy running a command and could not hear this session, so Claude on ${REMOTE_MACHINE_NAME} and the computer are most likely fine and it is the connection between them and this session that is down: ask the user to check that computer's network, and not to quit Claude there, which would stop the command it is running${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : "; and to say when it is back"}. Do not call ${REMOTE_MACHINE_NAME} again ${USES_ATTACHED_MACHINES_RETURN_NOTES ? `until a later attached-machines note says ${REMOTE_MACHINE_NAME} is reachable again, or the user says it is back or asks you to try again` : "in this turn"}: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is blocked.${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : " Check once more only when the user says it is back or asks you to try again."}
