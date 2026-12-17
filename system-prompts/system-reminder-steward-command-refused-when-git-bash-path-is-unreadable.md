<!--
name: "System Reminder: Steward command refused when Git Bash PATH is unreadable"
description: "Tells Claude to end an unattended pass when the watch cannot read the PATH from Git Bash."
ccVersion: "2.1.350"
variables:
  - "WATCH_STOP_COMMAND"
  - "WATCH_STOP_LOCATION_GUIDANCE"
-->
Claude Code did not run this: Claude Code couldn't read the PATH that Git Bash gives a command when it last asked, so this watch waits: until a check-in reads it no shell line runs, not even a read. Look for no other way: arm the wake-up that this turn's instructions ask for, tell the user in one line, and end the turn. If the user asked for this themselves, ask them to type ${WATCH_STOP_COMMAND}${WATCH_STOP_LOCATION_GUIDANCE}.
