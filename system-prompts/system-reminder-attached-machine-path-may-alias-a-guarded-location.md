<!--
name: "System Reminder: Attached machine path may alias a guarded location"
description: "Reports that nothing was read or written when the attached machine couldn't rule out a guarded path."
ccVersion: "2.1.350"
variables:
  - "MACHINE_NAME"
-->
On ${MACHINE_NAME} this path may be another name for a place that its rules or settings guard. Nothing was read or written. Tell the user if the file is needed.
