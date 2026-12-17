<!--
name: "System Reminder: Background MCP call and queued message"
description: "Tells Claude to answer the waiting message now, let the MCP call finish in the background, and check before making the same call again."
ccVersion: "2.1.350"
variables:
  - "MCP_TOOL_NAME"
  - "MOVED_FOR_QUEUED_MESSAGE"
  - "BACKGROUND_TASK_ID"
  - "FOREGROUND_WAIT_SECONDS"
  - "CALL_WAS_SKIPPED_BEHIND_IT"
  - "TASK_STOP_TOOL_NAME"
-->
MCP tool "${MCP_TOOL_NAME}" ${MOVED_FOR_QUEUED_MESSAGE ? `was moved to the background as task ${BACKGROUND_TASK_ID} so that a message that arrived while it was running can reach you; it was not interrupted and keeps running` : `is still running after ${FOREGROUND_WAIT_SECONDS}s. It was moved to the background as task ${BACKGROUND_TASK_ID} and keeps running`}. Reply to that message now, using other tools if it needs them, and end your reply as usual. The result normally follows here as a tool result when the call ends, so do not wait for it, look for it or make the call again.${CALL_WAS_SKIPPED_BEHIND_IT ? " Make a call that was skipped behind it again only once it has ended, if that call needs its work." : ""} If a later message comes and the result has not, the call may still be running or may be lost: check whether it did its work before you make it again. To stop it, use ${TASK_STOP_TOOL_NAME} with task_id "${BACKGROUND_TASK_ID}".
