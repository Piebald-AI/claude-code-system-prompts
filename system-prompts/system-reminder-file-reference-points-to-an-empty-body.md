<!--
name: "System Reminder: File reference points to an empty body"
description: "Tells Claude that an empty referenced body wasn't sent and to check whether it was saved before retrying."
ccVersion: "2.1.350"
variables:
  - "FILE_REFERENCE_PATH"
-->
${FILE_REFERENCE_PATH} is empty, so nothing was sent. If it was just written, make sure it is saved and make the call once more.
