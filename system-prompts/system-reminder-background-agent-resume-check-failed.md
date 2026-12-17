<!--
name: "System Reminder: Background agent resume check failed"
description: "Explains why an agent stayed stopped when Claude Code couldn't check whether this turn could resume it."
ccVersion: "2.1.350"
variables:
  - "AGENT_LABEL"
-->
Agent ${AGENT_LABEL} ended when the user stopped the background agents, and was not resumed: the check of whether this turn may resume it failed. Its work stays stopped until the user asks for it.
