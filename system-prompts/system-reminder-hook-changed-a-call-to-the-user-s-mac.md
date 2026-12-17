<!--
name: "System Reminder: Hook changed a call to the user's Mac"
description: "Explains why Claude Code denied a linked Mac tool call whose input a hook changed."
ccVersion: "2.1.350"
variables:
  - "HOOK_EVENT"
  - "TOOL_NAME"
-->
A ${HOOK_EVENT} hook changed the ${TOOL_NAME} call, and hooks can't change calls to the user's Mac. The call is denied.
