<!--
name: "System Reminder: Attached machine stopped answering (return not noted)"
description: "Follows the stopped-answering notice when the session is not tracking the machine's return, forbidding retries of non-idempotent commands until reconnection and further calls this turn, and allowing one recheck only when the user says it is back"
ccVersion: "2.1.350"
variables:
  - "REMOTE_MACHINE_NAME"
  - "WAS_COMMAND_RUNNING"
  - "UNANSWERED_CHECK_COUNT"
  - "ROUNDED_CHECK_INTERVAL_SECONDS"
  - "ASK_BEFORE_RUNNING_IN_CLOUD"
-->
${REMOTE_MACHINE_NAME} stopped answering ${WAS_COMMAND_RUNNING ? "while this command was running" : "after this command was sent to it"} (${UNANSWERED_CHECK_COUNT} checks about ${ROUNDED_CHECK_INTERVAL_SECONDS} s apart went unanswered). Its state is unknown — it may have completed, failed, ${WAS_COMMAND_RUNNING ? "or still be running" : "never started, or still be running"}. Do not retry non-idempotent commands on ${REMOTE_MACHINE_NAME} until ${REMOTE_MACHINE_NAME} reconnects, and do not call it again in this turn: ${ASK_BEFORE_RUNNING_IN_CLOUD ? `ask the user before you run here in the cloud what was meant for ${REMOTE_MACHINE_NAME}` : `do the rest of the task without ${REMOTE_MACHINE_NAME}`}, and tell the user what is blocked and what you could not verify. Check once more only when the user says it is back or asks you to try again.
