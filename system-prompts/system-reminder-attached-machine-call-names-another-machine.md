<!--
name: "System Reminder: Attached machine call names another machine"
description: "Tells the assistant to use the offered machine name after a request is sent under a different one."
ccVersion: "2.1.350"
variables:
  - "CURRENT_MACHINE_NAME"
-->
This call was for a different machine, not ${CURRENT_MACHINE_NAME}, so it didn't run. Send it again with the name that this session lists for the machine.
