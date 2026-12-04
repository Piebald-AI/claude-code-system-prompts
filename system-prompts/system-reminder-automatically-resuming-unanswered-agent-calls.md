<!--
name: "System Reminder: Automatically resuming unanswered agent calls"
description: "Tells Claude that unanswered agent calls are resuming from saved transcripts and that their notifications will report the results"
ccVersion: "2.1.336"
variables:
  - "INTERRUPTED_AGENT_LIST"
  - "SEND_MESSAGE_TOOL_NAME"
-->
The container was restarted in the middle of a turn. Every Agent call that turn left unanswered is being resumed automatically from its saved transcript, as these agents: ${INTERRUPTED_AGENT_LIST.join(", ")}. Wait for their notifications, which name each agent's task and give its result, before you do that work again. If one does not report back, send a message to its agent id with the ${SEND_MESSAGE_TOOL_NAME} tool to resume it.
