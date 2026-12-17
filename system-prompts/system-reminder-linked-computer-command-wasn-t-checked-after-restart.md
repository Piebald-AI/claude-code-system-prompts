<!--
name: "System Reminder: Linked computer command wasn't checked after restart"
description: "Asks the assistant to check a command's effect when the restarted session hasn't asked the desktop host what happened."
ccVersion: "2.1.350"
variables:
  - "IS_DESKTOP_APP_HOST"
-->
This chat restarted while this command was running on the user's computer, and the ${IS_DESKTOP_APP_HOST?"app on the user's Mac":"Claude desktop app"} has not been asked about it since, so what became of the command is unknown. It may have run there (partially or fully): check its effect before repeating it.
