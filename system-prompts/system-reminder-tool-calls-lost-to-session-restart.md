<!--
name: "System Reminder: Tool calls lost to session restart"
description: "Introduces a reminder when the previous turn lost tool results because the session restarted"
ccVersion: "2.1.334"
variables:
  - "LOST_CALL_COUNT"
-->
This session restarted during your previous turn. Besides the tool calls answered above, that turn had also issued ${LOST_CALL_COUNT===1?"a call whose result was":"calls whose results were"} lost to the restart
