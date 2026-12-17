<!--
name: "System Reminder: Background agent resume needs the main conversation"
description: "Explains why an attempt to resume an agent stopped by the user did not run and who can resume it."
ccVersion: "2.1.350"
variables:
  - "AGENT_LABEL"
-->
Agent ${AGENT_LABEL} ended when the user stopped the background agents, and was not resumed. Only Claude's own message from the main conversation can resume it. Its work stays undone unless the sender does it or the main conversation resumes the agent.
