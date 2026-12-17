<!--
name: "System Reminder: Auto mode retry with repository context"
description: "Asks for another review when the first one wasn't told which repository the call uses."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
  - "REVIEWER_LABEL"
-->
This is not a judgement against ${TOOL_NAME}. Repeat the identical ${TOOL_NAME} call once now; it will be reviewed with the repository it runs in. (${REVIEWER_LABEL} was not told about that repository, so that review does not count.)
