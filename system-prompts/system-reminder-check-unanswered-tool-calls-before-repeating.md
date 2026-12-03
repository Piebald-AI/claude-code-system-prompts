<!--
name: "System Reminder: Check unanswered tool calls before repeating"
description: "Lists the calls without results and tells Claude to check what ran and whether repeating them is still needed"
ccVersion: "2.1.334"
variables:
  - "LOST_CALL_INTRO"
  - "LOST_CALL_LABELS"
  - "LOST_CALL_COUNT"
  - "UNSHOWN_CALLS_NOTE"
-->
${LOST_CALL_INTRO}: ${LOST_CALL_LABELS.join(", ")} — ${LOST_CALL_COUNT===1?"it":"they"} may not have run, or not completely.${UNSHOWN_CALLS_NOTE} Check before issuing ${LOST_CALL_COUNT===1?"it":"them"} again, and decide whether ${LOST_CALL_COUNT===1?"it is":"they are"} still needed.
