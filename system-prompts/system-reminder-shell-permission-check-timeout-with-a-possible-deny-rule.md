<!--
name: "System Reminder: Shell permission check timeout with a possible deny rule"
description: "Reports why a shell command didn't run when its permission check timed out on a possible deny rule."
ccVersion: "2.1.350"
variables:
  - "DENY_RULE"
-->
This command didn't run. Its permission check didn't finish, and its text may match the deny rule ${DENY_RULE}. Shorter commands may let the check finish.
