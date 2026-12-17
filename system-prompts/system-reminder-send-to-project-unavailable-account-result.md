<!--
name: "System Reminder: Send to Project unavailable account result"
description: "Tells Claude that nothing was created or sent when the user's account can't use Claude Projects."
ccVersion: "2.1.350"
variables:
  - "UNAVAILABILITY_REASON"
-->
Nothing was created or sent: Claude Projects isn’t available to this account: ${UNAVAILABILITY_REASON}. Tell the user, and suggest running /send-to-project again if the cause looks temporary.
