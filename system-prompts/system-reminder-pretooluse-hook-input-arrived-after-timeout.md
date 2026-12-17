<!--
name: "System Reminder: PreToolUse hook input arrived after timeout"
description: "Tells Claude to make the call again after the hook's replacement input arrived too late for the original call."
ccVersion: "2.1.350"
variables:
  - "HOOK_LABEL"
-->
[${HOOK_LABEL}]: the hook's new input was read after its timeout, so this call was not run. Make the call again.
