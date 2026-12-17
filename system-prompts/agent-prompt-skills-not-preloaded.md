<!--
name: "Agent Prompt: Skills not preloaded"
description: "Names the requested skills that a spawned agent couldn't load and tells it to report what's missing."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAMES"
-->
These skills weren't preloaded: ${SKILL_NAMES}. A deny rule or setting keeps them from this agent, or their files couldn't be read. Tell the person who asked that they're missing.
