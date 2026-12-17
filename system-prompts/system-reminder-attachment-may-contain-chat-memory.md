<!--
name: "System Reminder: Attachment may contain chat memory"
description: "Explains why an attachment that may contain claude.ai chat or memory text wasn't sent."
ccVersion: "2.1.350"
variables:
  - "ATTACHMENT_NAME"
-->
Attachment "${ATTACHMENT_NAME}" can hold text from claude.ai chats or chat memory, or could not be checked for it, so it is not sent.
