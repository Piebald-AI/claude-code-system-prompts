<!--
name: "System Reminder: Subagent shell clamp cannot verify the command"
description: "Explains that the agent shell permission check cannot match some command structures and asks for a simpler form."
ccVersion: "2.1.350"
variables:
  - "SHELL_TOOL_NAME"
  - "TRIMMED_COMMAND"
-->
Permission to use ${SHELL_TOOL_NAME} with command ${TRIMMED_COMMAND} has been denied: this agent's Bash use is clamped to a fixed set of command forms (per-spawn bashCommandClamp), and the command has structure the clamp cannot verify (substitution, control flow, or an undecomposable compound) — no clamp rule can admit it. Issue plain commands matching the clamped forms.
