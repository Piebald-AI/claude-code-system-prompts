<!--
name: "System Reminder: PreToolUse agent hook stopped with fallback off"
description: "Explains why Claude should report a blocked tool call instead of trying to get around the hook."
ccVersion: "2.1.350"
variables:
  - "HOOK_LABEL"
-->
[${HOOK_LABEL}]: Blocked: this call was not run, because the hook could not check it. Safeguards stopped the hook's model, and this session doesn't switch to another model. The same call is likely to be blocked again, so tell the user. Claude shouldn't change the hook or reword the call to get past it.
