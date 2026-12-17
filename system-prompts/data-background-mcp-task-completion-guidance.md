<!--
name: "Data: Background MCP task completion guidance"
description: "Explains when an MCP task result can wake the chat and tells Claude how to report it when it arrives"
ccVersion: "2.1.350"
variables:
  - "BACKGROUND_TASK_ID"
  - "CAN_NOTIFY_WITHOUT_NEW_USER_MESSAGE"
  - "IS_SCHEDULED_RUN"
  - "HAS_EXTERNAL_TASK_WAKE"
  - "KEEPS_SESSION_UP_FOR_TASK"
  - "TASK_WAIT_MINUTES"
  - "CAN_RESUME_TASK_TRACKING"
  - "STARTING_SESSION_ID"
-->
To stop it, use TaskStop with task_id "${BACKGROUND_TASK_ID}"${CAN_NOTIFY_WITHOUT_NEW_USER_MESSAGE?`; the result arrives as a task notification.${IS_SCHEDULED_RUN?" This scheduled run is not over while the task is open: after you end your turn, the task's end starts you again with the result. So do the work that does not need the result, then end your turn without reporting, and report once the result has arrived. If a tool ends your turn without posting, it is right to use it here. Report sooner only what cannot wait. Do not wait for it with a sleep or by calling the server's tools again.":HAS_EXTERNAL_TASK_WAKE?" A signal from outside this chat starts it again at this task's end, even after it has gone quiet. Tell the user that you will report back when it is done, and that if they hear nothing (that signal can be lost), they can send any message here to check on the task. When the result arrives nobody may be at the chat, so report it before you call another tool: a call that waits for an approval would keep the news from the user.":KEEPS_SESSION_UP_FOR_TASK?` If you have nothing else to do meanwhile, tell the user in one sentence what is running. Tell them too that if they hear nothing, they can send any message here to check on it. Then end your reply. This chat stays up for the task for up to ${TASK_WAIT_MINUTES} minutes: its end starts you again with the result. Do not wait for it with a sleep or by calling the server's tools again.`:""}${CAN_RESUME_TASK_TRACKING?` Only if the user asks about exiting Claude Code: the task keeps running on the server; checking stops when this session ends, and starts again if they resume the session that started it (${STARTING_SESSION_ID}) from this folder. If this conversation has since moved to a background session and the task moved with it, that session checks on the task instead.`:""}`:". The result reaches you as a task notification. If the task finishes soon, that happens by itself; once this chat has been quiet for a while, the result may not be fetched until the user sends another message. So do not tell the user you will report back when it is done. Tell them that if they hear nothing, they can send any message here to check on the task."}
