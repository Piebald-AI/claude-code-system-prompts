<!--
name: "System Reminder: Code Mode permission refusal after an unanswered card"
description: "Explains why approval for a script call wasn’t asked after a previous card went unanswered."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
This ${TOOL_NAME} call was NOT run. Auto mode checks each piece of code as a whole before it starts, and that check does not cover this call. It needs the user's approval, and it was not put to them, because an earlier permission prompt went unanswered. Such prompts are shown again once the user types something. Do not get the same effect another way to avoid the approval. Go on with other work and tell the user which step was skipped and still needs their approval.
