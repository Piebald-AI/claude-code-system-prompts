<!--
name: "Data: Background MCP task completion guidance"
description: "Explains when an MCP task result can wake the chat and tells Claude how to report it when it arrives"
ccVersion: "2.1.336"
variables:
  - "TASK_STOP_INSTRUCTION"
  - "HAS_EXTERNAL_TASK_WAKE"
  - "CAN_WAIT_FOR_TASK_AFTER_REPLY"
  - "MATH_OBJECT"
  - "TASK_WAIT_LIMIT_MS"
  - "EXIT_AND_RESUME_GUIDANCE"
-->
${TASK_STOP_INSTRUCTION}; the result arrives as a task notification.${HAS_EXTERNAL_TASK_WAKE?" A signal from outside this chat starts it again at this task's end, even after it has gone quiet. Tell the user that you will report back when it is done, and that if they hear nothing (that signal can be lost), they can send any message here to check on the task. When the result arrives nobody may be at the chat, so report it before you call another tool: a call that waits for an approval would keep the news from the user.":CAN_WAIT_FOR_TASK_AFTER_REPLY?` If you have nothing else to do meanwhile, tell the user in one sentence what is running. Tell them too that if they hear nothing, they can send any message here to check on it. Then end your reply. This chat stays up for the task for up to ${MATH_OBJECT.floor(TASK_WAIT_LIMIT_MS/60000)} minutes: its end starts you again with the result. Do not wait for it with a sleep or by calling the server's tools again.`:""}${EXIT_AND_RESUME_GUIDANCE}
