<!--
name: "System Reminder: Attached machine could not be reached (cause unknown)"
description: "Follows the could-not-be-reached notice when no cause is known, asking the user to check that Claude is running and still connected on the machine, barring further calls this turn or until a later note says it is reachable, and telling the user what is blocked"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "LAST_HEARD_UTC"
  - "UNREACHABLE_REASON"
  - "USES_ATTACHED_MACHINES_RETURN_NOTES"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} could not be reached from this session (${LAST_HEARD_UTC ? `last heard from at ${LAST_HEARD_UTC} UTC; ` : ""}${UNREACHABLE_REASON}); the call did not run. If Claude is not running on ${REMOTE_MACHINE_NAME}, or is no longer connected to this session, ask the user to check it${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : ", and to say when it is back"}. Do not call ${REMOTE_MACHINE_NAME} again ${USES_ATTACHED_MACHINES_RETURN_NOTES ? `until a later attached-machines note says ${REMOTE_MACHINE_NAME} is reachable again, or the user says it is back or asks you to try again` : "in this turn"}: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is blocked.${USES_ATTACHED_MACHINES_RETURN_NOTES ? "" : " Check once more only when the user says it is back or asks you to try again."}
