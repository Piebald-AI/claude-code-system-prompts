<!--
name: "System Reminder: MCP task question no longer on screen"
description: "Tells Claude that an MCP task still needs an answer even though the question is no longer visible, and when to show it again."
ccVersion: "2.1.350"
variables:
  - "MCP_TASK_ID"
-->
The question of task ${MCP_TASK_ID} is not on the user's screen now, because other input came first or the question changed. The task still waits for the user's answer. Deal with any new input, then call this tool again before you end your turn, unless the user said otherwise.
