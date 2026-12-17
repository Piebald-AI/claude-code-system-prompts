<!--
name: "System Reminder: Batched MCP task notification saved to a file"
description: "Points Claude to the full result when several tasks finish together and their notifications show only the start."
ccVersion: "2.1.350"
variables:
  - "CHARACTER_COUNT"
  - "SAVED_RESULT_PATH"
  - "RESULT_HINT_SUFFIX"
-->
[Only the start is shown, because several tasks reported together. The ${CHARACTER_COUNT} characters that this notification would hold were saved to ${SAVED_RESULT_PATH}; read them with Read (offset and limit) or, if a line is too long for that, by character range with a shell tool.]${RESULT_HINT_SUFFIX}
