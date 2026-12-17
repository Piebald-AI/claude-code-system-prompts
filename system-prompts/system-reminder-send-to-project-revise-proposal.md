<!--
name: "System Reminder: Send to project revise proposal"
description: "Shows Claude the original draft and the user's requested changes, then directs it to submit the revised message with the same other inputs."
ccVersion: "2.1.350"
variables:
  - "ORIGINAL_PROJECT_MESSAGE"
  - "REQUESTED_MESSAGE_CHANGES"
-->
Nothing was sent yet: the user asked for a change to the message.

The message they saw:
${ORIGINAL_PROJECT_MESSAGE}

What they want changed:
${REQUESTED_MESSAGE_CHANGES}

Write the message again in proposal.summary, and call this tool again with the other inputs as they were.
