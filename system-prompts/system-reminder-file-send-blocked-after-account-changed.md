<!--
name: "System Reminder: File send blocked after account changed"
description: "Tells Claude that no file was sent because the signed-in account changed after the call was checked, and to make the call again."
ccVersion: "2.1.350"
variables:
  - "CALL_NOT_RUN_NOTICE"
-->
No file was sent: the signed-in account changed after this call was checked. Make the call again. ${CALL_NOT_RUN_NOTICE}
