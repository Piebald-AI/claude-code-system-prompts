<!--
name: "System Reminder: Bash wait must run alone in the foreground"
description: "Explains how to retry a local Bash wait that was combined with other commands or run in the background."
ccVersion: "2.1.350"
variables:
  - "BACKGROUND_TASK_ID"
-->
Not run. `wait ${BACKGROUND_TASK_ID}` works only as the whole command, in the foreground. Run exactly that, then run the rest after it returns.
