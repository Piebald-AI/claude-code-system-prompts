<!--
name: "Tool Parameter: Agent effort"
description: "Explains relative reasoning effort and when the model may specify a named level for a new Agent call."
ccVersion: "2.1.350"
variables:
  - "AGENT_EFFORT_LEVELS"
-->
Reasoning effort for this agent. "lower" or "higher" is one step from the effort the agent would otherwise run at (normally yours), on whatever model it would otherwise use. Pass "lower" when the brief is mechanical and checkable against itself — bounded search, grep-and-report, a pattern you spelled out. Pass "higher" when the piece is the hard part of the task, or when a wrong answer would be costly or hard to spot — a proof or derivation, a root cause that survived a first look, a design choice the rest builds on, an independent check of a result you'll rely on. Omit when neither clearly applies. Name a level (${AGENT_EFFORT_LEVELS.join(", ")}) ONLY when the user, or instructions such as CLAUDE.md or a skill, explicitly ask for that level. "lower" and "higher" are ignored for subagent_type: "fork", isolation: "remote", and teammates.
