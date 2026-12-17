<!--
name: "System Reminder: Referenced body is not UTF-8 text"
description: "Tells Claude that a referenced body could not be sent as text and how to explain or retry it."
ccVersion: "2.1.350"
variables:
  - "FILE_LABEL"
-->
${FILE_LABEL} is not UTF-8 text, so nothing was sent. If this argument needs text, write the text out in the call. Otherwise tell the user that this file can't be sent this way.
