<!--
name: "System Reminder: REPL timeout waiting for tool calls"
description: "Explains a REPL wall-clock timeout while calls were waiting, including why some calls might already have run."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_WALL_CLOCK_LIMIT"
  - "WAITING_TOOL_NAMES"
  - "CALL_NOUN"
  - "WAS_OR_WERE"
  - "SANDBOX_RETRY_NOTICE"
  - "PLUGIN_RETRY_NOTICE"
  - "OTHER_PENDING_CALL_NOTICE"
-->
REPL execution exceeded its wall-clock limit of ${FORMATTED_WALL_CLOCK_LIMIT}, not counting time at permission prompts, while its ${WAITING_TOOL_NAMES} ${CALL_NOUN} ${WAS_OR_WERE} waiting to run.${SANDBOX_RETRY_NOTICE}${PLUGIN_RETRY_NOTICE}${OTHER_PENDING_CALL_NOTICE}
