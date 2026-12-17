<!--
name: "System Reminder: One shell command approved outside the sandbox"
description: "Names the approved command and explains that only that command may be retried outside the sandbox."
ccVersion: "2.1.350"
variables:
  - "QUOTED_APPROVED_COMMAND"
-->
Permission granted to run this exact command outside the sandbox, as one whole string: ${QUOTED_APPROVED_COMMAND}. This does not approve any other command. You may retry it with `dangerouslyDisableSandbox: true`.
