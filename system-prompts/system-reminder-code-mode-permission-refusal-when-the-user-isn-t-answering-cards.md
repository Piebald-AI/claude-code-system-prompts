<!--
name: "System Reminder: Code Mode permission refusal when the user isn’t answering cards"
description: "Tells Claude to keep working and report the skipped call when the user isn’t answering permission cards."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
This ${TOOL_NAME} call was NOT run. Auto mode checks each piece of code as a whole before it starts, and that check does not cover this call. It needs the user's approval, and the user is not answering permission prompts at the moment. Do not get the same effect another way to avoid the approval. Go on with other work and tell the user which step was skipped and still needs their approval.
