<!--
name: "System Reminder: Projects tool requires a direct call"
description: "Tells Claude to call Projects directly rather than from a script when the current session only supports direct access."
ccVersion: "2.1.350"
variables:
  - "PROJECT_CALL_LABEL"
-->
${PROJECT_CALL_LABEL} did not run. In this session a script cannot call the Projects tool. Call the tool directly.
