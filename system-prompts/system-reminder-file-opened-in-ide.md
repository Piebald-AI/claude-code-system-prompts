<!--
name: "System Reminder: File opened in IDE"
description: "Notification that user opened a file in IDE"
ccVersion: "2.1.350"
variables:
  - "HAS_PROMPT_UUID"
  - "ESCAPED_ATTACHMENT_FILENAME"
-->
${HAS_PROMPT_UUID ? "At this point, the" : "The"} user opened the file ${ESCAPED_ATTACHMENT_FILENAME} in the IDE. This may or may not be related to the current task.
