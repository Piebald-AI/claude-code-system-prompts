<!--
name: "System Reminder: Interrupted agents paused for a new user message"
description: "Explains why agents interrupted by a restart weren't resumed before Claude read the user's new message"
ccVersion: "2.1.336"
variables:
  - "INTERRUPTED_AGENT_LIST"
  - "AGENT_RESUME_GUIDANCE"
-->
The container was restarted. These agents are stopped, and were not resumed, so that you read the new message first: ${INTERRUPTED_AGENT_LIST.join(", ")}. ${AGENT_RESUME_GUIDANCE}
