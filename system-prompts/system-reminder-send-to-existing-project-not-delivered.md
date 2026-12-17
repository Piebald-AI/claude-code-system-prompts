<!--
name: "System Reminder: Send to existing project not delivered"
description: "Tells Claude what to report when a send to an existing project didn’t get through."
ccVersion: "2.1.350"
variables:
  - "PROJECT_LINK_LABEL"
  - "PROJECT_URL"
  - "BROWSER_AND_SETUP_CARD_LINES"
  - "RESULT_NOTE_LINES"
  - "PROJECT_DELIVERY_DETAILS"
-->
Nothing reached [${PROJECT_LINK_LABEL}](${PROJECT_URL}).${BROWSER_AND_SETUP_CARD_LINES}${RESULT_NOTE_LINES}
Run /send-to-project again if the cause looks temporary.

Reply to the user with the lines above and nothing else: one per line, in this order and wording, each markdown link kept as written. Never show an id or a bare URL.
For your reference only: ${PROJECT_DELIVERY_DETAILS}
