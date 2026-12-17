<!--
name: "System Reminder: Linked desktop call lost after a restart"
description: "Corrects the earlier status after the linked app says it has no record of the call and asks Claude to check the effects before retrying."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "CALL_DESCRIPTION"
  - "PREVIOUS_STATUS"
  - "IS_DESKTOP_APP_HOST"
-->
Correction: the earlier ${TOOL_NAME} call on the user's computer — ${CALL_DESCRIPTION} — ${PREVIOUS_STATUS}. The ${IS_DESKTOP_APP_HOST ? "app on the user's Mac" : "Claude desktop app"} has restarted since and has no record of it. It may have run there (partially or fully): check its effect before repeating it.
