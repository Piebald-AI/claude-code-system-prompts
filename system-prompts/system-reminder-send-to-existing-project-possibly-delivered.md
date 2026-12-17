<!--
name: "System Reminder: Send to existing project possibly delivered"
description: "Tells Claude what to report when a send to an existing project might have reached it."
ccVersion: "2.1.350"
variables:
  - "MESSAGE_OR_BRIEF"
  - "PROJECT_LINK_LABEL"
  - "PROJECT_URL"
  - "BROWSER_AND_SETUP_CARD_LINES"
  - "RESULT_NOTE_LINES"
  - "PROJECT_DELIVERY_DETAILS"
-->
The ${MESSAGE_OR_BRIEF} may have reached [${PROJECT_LINK_LABEL}](${PROJECT_URL}).${BROWSER_AND_SETUP_CARD_LINES}${RESULT_NOTE_LINES}

Reply to the user with the lines above and nothing else: one per line, in this order and wording, each markdown link kept as written. Never show an id or a bare URL. Do not call this tool again in this run.
For your reference only: ${PROJECT_DELIVERY_DETAILS}
