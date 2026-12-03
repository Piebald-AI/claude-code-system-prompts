<!--
name: "System Reminder: Earlier tool calls missing from context"
description: "Introduces a reminder about an earlier unanswered tool call that isn't visible in the current conversation"
ccVersion: "2.1.334"
variables:
  - "LOST_CALL_COUNT"
-->
Earlier you issued ${LOST_CALL_COUNT===1?"a tool call that is not shown here and that has":"tool calls that are not shown here and that have"} no result
