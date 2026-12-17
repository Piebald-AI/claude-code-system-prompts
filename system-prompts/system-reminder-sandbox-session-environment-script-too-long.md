<!--
name: "System Reminder: Sandbox session environment script too long"
description: "Explains that the session's environment script can make even a short shell command too large to run."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_COMMAND_BYTES"
-->
Most of that size is not the command: the command itself is ${FORMATTED_COMMAND_BYTES}, and no part of it ran. Before each command comes the session's environment script, from SessionStart hooks or CLAUDE_ENV_FILE, which is likely too long. If a short command is refused too, tell the user.
