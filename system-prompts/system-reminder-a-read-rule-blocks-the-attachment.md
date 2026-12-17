<!--
name: "System Reminder: A read rule blocks the attachment"
description: "Tells Claude to leave out the blocked attachment and explain why to the user."
ccVersion: "2.1.350"
variables:
  - "ATTACHMENT_NAME"
-->
Attachment "${ATTACHMENT_NAME}" is covered by a Read deny rule in the permission settings, so it is not sent. Leave it out, and tell the user why.
