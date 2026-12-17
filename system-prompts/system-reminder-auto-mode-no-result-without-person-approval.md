<!--
name: "System Reminder: Auto mode no result without person approval"
description: "Explains why an operation didn't run when auto mode returned no verdict and no person approved it."
ccVersion: "2.1.350"
variables:
  - "REQUESTED_TOOL_NAME"
-->
${REQUESTED_TOOL_NAME} was not run: auto mode's safety check gave no result, and no person approved it in the check's place. This is not a judgment that it is unsafe. Continue with work that doesn't need it, then tell the user that it was not run and why.
