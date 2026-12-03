<!--
name: "System Reminder: Prior turn tool calls missing from transcript"
description: "Introduces a reminder about calls from the previous turn that went unanswered alongside calls with visible results"
ccVersion: "2.1.334"
variables:
  - "LOST_CALL_COUNT"
-->
Besides the tool calls answered above, your previous turn had also issued ${LOST_CALL_COUNT===1?"a call that is no longer shown above and that has":"calls that are no longer shown above and that have"} no result
