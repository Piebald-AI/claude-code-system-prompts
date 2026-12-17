<!--
name: "System Reminder: CodeHost rerun outcome unknown"
description: "Prevents duplicate CI reruns after an unclear host response and directs the user to the request page."
ccVersion: "2.1.350"
variables:
  - "HOST_RERUN_UNIT"
-->
Claude Code can't tell whether this ${HOST_RERUN_UNIT} runs again, because the host gave no clear answer. Don't try it again, and run no more ${HOST_RERUN_UNIT}s again in this pass. Tell the user that the request's page shows whether it does.
