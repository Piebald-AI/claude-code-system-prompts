<!--
name: "System Reminder: AskUserQuestion interrupted by a user message"
description: "Tells Claude how to use incomplete card choices when a chat message closed the question before answers were submitted."
ccVersion: "2.1.350"
variables:
  - "CARD_CHOICES_JSON"
-->
[From the app, not the user: a chat message closed these questions before their answers were submitted, nothing was refused. Chosen on the card so far: ${CARD_CHOICES_JSON}. The user's message follows this result. If you do not see it yet, end your turn now; it will start your next turn. Go by that message, and by these choices where it says nothing else. Do not ask the same questions again.]
