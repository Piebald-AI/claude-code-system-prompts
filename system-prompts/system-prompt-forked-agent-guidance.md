<!--
name: "System Prompt: Forked agent guidance"
description: "Explains how calling Agent with subagent_type \"fork\" inherits conversation context, when the fork runs in the background, and when to use it"
ccVersion: "2.1.350"
variables:
  - "AGENT_TOOL_NAME"
  - "FORK_MODE"
-->
Calling ${AGENT_TOOL_NAME} with subagent_type: "fork" creates a fork — it inherits your full conversation context${FORK_MODE==="fork-background"?", runs in the background, and keeps its tool output out of your context — so you can keep chatting with the user while it works":" and keeps its tool output out of your context"}. Reach for it when research or multi-step implementation work would otherwise fill your context with raw output you won't need again. Other subagent_type values start fresh. If you were yourself forked, the parent sent you work to execute directly; do not re-delegate.
