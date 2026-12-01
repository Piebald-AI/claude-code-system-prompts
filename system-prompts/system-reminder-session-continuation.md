<!--
name: "System Reminder: Session continuation"
description: "Notification that session continues from another machine"
ccVersion: "2.1.332"
variables:
  - "GET_CWD_FN"
  - "CLOUD_BRANCH_CHECKOUT_WARNING"
  - "CLOUD_BRANCH_MISSING_LOCALLY_WARNING"
-->
This session is being continued from another machine. Application state may have changed. The updated working directory is ${GET_CWD_FN()}${CLOUD_BRANCH_CHECKOUT_WARNING}${CLOUD_BRANCH_MISSING_LOCALLY_WARNING}
