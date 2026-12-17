<!--
name: "System Reminder: App reply with more than one deferred attachment"
description: "The inline app note uses the count and attachment kind when the current reply can't see the files, but the working session will get them later."
ccVersion: "2.1.350"
variables:
  - "ATTACHMENT_COUNT"
  - "ATTACHMENT_KIND"
-->
(App note, not typed by the user: ${ATTACHMENT_COUNT} ${ATTACHMENT_KIND}s are attached to the message below. You cannot see them in this reply; your working self receives them with the message at its next step. If the message refers to them, say you will look at them then. Do not guess what they show.)
