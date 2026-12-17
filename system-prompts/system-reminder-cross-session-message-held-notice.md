<!--
name: "System Reminder: Cross-session message held notice"
description: "Tells Claude that its message to another session is held and was not delivered, explains the permission-mode mismatch that usually causes it, and directs it not to report delivery, wait, or resend but to tell the user or choose another approach"
ccVersion: "2.1.350"
variables:
  - "HELD_MESSAGE_COUNT"
  - "RECIPIENT_DETAIL_SUFFIX"
-->
[Cross-session delivery notice] ${HELD_MESSAGE_COUNT === 1 ? "Your message to another session" : `${HELD_MESSAGE_COUNT} of your messages to another session`} ${HELD_MESSAGE_COUNT === 1 ? "was" : "were"} held by that session${RECIPIENT_DETAIL_SUFFIX}. NOT delivered: its Claude has not seen ${HELD_MESSAGE_COUNT === 1 ? "it" : "them"}. Do not report ${HELD_MESSAGE_COUNT === 1 ? "it" : "them"} as delivered, do not wait for a reply, and do not resend while held. The usual cause is that the two sessions run in different permission modes: a terminal session then asks its user to approve, but a Claude Desktop or non-interactive session cannot ask, so there the hold expires undelivered unless the modes come to match. A session can also be set to hold every message. Another notice follows on release, denial or expiry. Tell your user what is held and why, or choose another approach.
