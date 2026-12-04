<!--
name: "System Reminder: Resume interrupted agents from a short list"
description: "Names stopped agents whose results were lost and directs Claude to resume them from saved transcripts before relaunching"
ccVersion: "2.1.336"
variables:
  - "INTERRUPTED_AGENT_LIST"
  - "SEND_MESSAGE_TOOL_NAME"
-->
The container was restarted in the middle of a turn. These agents, which you launched in that turn, are now stopped, and their results never reached you: ${INTERRUPTED_AGENT_LIST.join(", ")}. If you still need an agent's result, resume it rather than launch it again: send a message to its agent id with the ${SEND_MESSAGE_TOOL_NAME} tool. It continues from its saved transcript, which still holds its task. If the resume fails, launch the agent again.
