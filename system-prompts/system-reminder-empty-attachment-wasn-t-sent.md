<!--
name: "System Reminder: Empty attachment wasn't sent"
description: "Tells Claude to wait for file content before trying again or to leave the empty attachment out."
ccVersion: "2.1.350"
variables:
  - "ATTACHMENT_NAME"
-->
Attachment "${ATTACHMENT_NAME}" is empty (0 bytes), so nothing was sent. Check what writes it, and send it again once it has content, or leave it out if it is meant to be empty.
