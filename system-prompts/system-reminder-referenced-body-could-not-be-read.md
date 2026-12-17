<!--
name: "System Reminder: Referenced body could not be read"
description: "Tells Claude to retry once when a referenced text body cannot be read and report a second failure."
ccVersion: "2.1.350"
variables:
  - "FILE_LABEL"
-->
${FILE_LABEL} couldn't be read just now, so nothing was sent. Make the call once more. If it fails again, tell the user.
