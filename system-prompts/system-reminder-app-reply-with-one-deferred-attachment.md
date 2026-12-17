<!--
name: "System Reminder: App reply with one deferred attachment"
description: "The inline app note repeats the same attachment kind in the singular case; both positions come from the second formatter argument."
ccVersion: "2.1.350"
variables:
  - "ATTACHMENT_KIND"
-->
(App note, not typed by the user: 1 ${ATTACHMENT_KIND} is attached to the message below. You cannot see the ${ATTACHMENT_KIND} in this reply; your working self receives it with the message at its next step. If the message refers to it, say you will look at it then. Do not guess what it shows.)
