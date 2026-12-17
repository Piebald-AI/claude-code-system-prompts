<!--
name: "System Reminder: Linked computer restarted and lost the command record"
description: "Tells the assistant to check the command's effect after the desktop host reports that it restarted and has no record."
ccVersion: "2.1.350"
variables:
  - "CALL_OUTCOME_LEAD"
  - "IS_DESKTOP_APP_HOST"
-->
${CALL_OUTCOME_LEAD}, and the ${IS_DESKTOP_APP_HOST?"app on the user's Mac":"Claude desktop app"} has restarted since and has no record of it. It may have run there (partially or fully): check its effect before repeating it.
