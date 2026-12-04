<!--
name: "System Reminder: Interrupted agents resuming from saved transcripts"
description: "Lists interrupted agents that are resuming automatically and explains when to ask one to continue if no result arrives"
ccVersion: "2.1.336"
variables:
  - "INTERRUPTED_AGENTS_INTRO"
  - "INTERRUPTED_AGENT_LIST"
  - "SEND_MESSAGE_TOOL_NAME"
-->
${INTERRUPTED_AGENTS_INTRO}, and its result never reached you. Each is being resumed automatically from its saved transcript and goes on with its task where it stopped.
${INTERRUPTED_AGENT_LIST.join(`
`)}
You need not launch any of them again. You get each agent's result in a notification when it is done. If one does not report back, send a message to its agent id with the ${SEND_MESSAGE_TOOL_NAME} tool to resume it.
