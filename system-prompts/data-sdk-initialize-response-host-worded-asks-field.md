<!--
name: "Data: SDK initialize response host_worded_asks field"
description: "Tells the desktop host whether the session accepts permission wording from the host's PreToolUse hook."
ccVersion: "2.1.350"
-->
@internal Desktop host only: true when this session reads permissionDisplay from the host's PreToolUse hook, on an ask or beside no decision (coreSchemas.ts HookPermissionDisplaySchema), and sends its asks to the host as can_use_tool requests. Absent otherwise. Send permissionDisplay only when this is true, and check each can_use_tool request for the words: the CLI may send an ask without them.
