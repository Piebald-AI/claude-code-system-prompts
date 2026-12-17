<!--
name: "System Reminder: Referenced file path can't be used"
description: "Tells Claude to check the file path, explain the refusal, and flag when sending a copy is also forbidden."
ccVersion: "2.1.350"
variables:
  - "FILE_REFERENCE_PATH"
  - "COPY_IS_ALSO_BLOCKED"
-->
Nothing was sent because ${FILE_REFERENCE_PATH} either does not exist or can't be sent by reference from here (this message doesn't say which). Check the path. If it is right, ${COPY_IS_ALSO_BLOCKED ? "a copy of it shouldn't be sent either, so " : ""}tell the user that this file can't be sent by reference, and ask what they'd like to do.
