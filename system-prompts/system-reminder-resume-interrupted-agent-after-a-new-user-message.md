<!--
name: "System Reminder: Resume interrupted agent after a new user message"
description: "Tells Claude to use the saved transcript if the user's new message means an interrupted agent should continue"
ccVersion: "2.1.336"
variables:
  - "SEND_MESSAGE_TOOL_NAME"
-->
If an agent's work should go on, resume it rather than launch it again: send a message to its agent id with the ${SEND_MESSAGE_TOOL_NAME} tool. It continues from its saved transcript, which still holds its task.
