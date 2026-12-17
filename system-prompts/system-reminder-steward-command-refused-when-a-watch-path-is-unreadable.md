<!--
name: "System Reminder: Steward command refused when a watch path is unreadable"
description: "Tells Claude to retry once when the watch cannot read a file or reach a folder, then wait if the refusal repeats."
ccVersion: "2.1.350"
variables:
  - "REFUSAL_REASON"
  - "WATCH_STOP_COMMAND"
  - "WATCH_STOP_LOCATION_GUIDANCE"
-->
Claude Code did not run this: ${REFUSAL_REASON}. Nothing has ended. This watch waits. Try it once more. If it is refused again, look for no other way: arm the wake-up that this turn's instructions ask for, tell the user in one line, and end the turn. If the user asked for this themselves, ask them to type ${WATCH_STOP_COMMAND}${WATCH_STOP_LOCATION_GUIDANCE}.
