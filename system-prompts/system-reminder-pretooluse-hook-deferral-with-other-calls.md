<!--
name: "System Reminder: PreToolUse hook deferral with other calls"
description: "Tells Claude that a PreToolUse hook deferred one of several calls in the same response, and asks it to make that call on its own."
ccVersion: "2.1.350"
variables:
  - "HOOK_NAME"
-->
A PreToolUse hook (${HOOK_NAME}) deferred this call, but it can't wait with other calls in the same response, so it didn't run. Make it again as the only call in a response.
