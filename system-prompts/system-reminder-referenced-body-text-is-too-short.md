<!--
name: "System Reminder: Referenced body text is too short"
description: "Tells Claude to write a short text argument inline when a reference is refused for being under 2,000 characters."
ccVersion: "2.1.350"
variables:
  - "FILE_LABEL"
-->
${FILE_LABEL} has fewer than 2,000 characters, so nothing was sent. For text this short, write the text out in the call.
