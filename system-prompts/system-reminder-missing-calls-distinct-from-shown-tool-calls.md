<!--
name: "System Reminder: Missing calls distinct from shown tool calls"
description: "Clarifies that the unanswered calls the reminder lists aren't the calls already visible in the conversation"
ccVersion: "2.1.334"
variables:
  - "LOST_CALL_COUNT"
-->
 ${LOST_CALL_COUNT===1?"It is":"They are"} none of the calls shown above.
