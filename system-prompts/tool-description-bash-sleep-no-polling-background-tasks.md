<!--
name: "Tool Description: Bash (sleep — no polling background tasks)"
description: "Bash tool instruction: do not poll background tasks, wait for notification"
ccVersion: "2.1.350"
variables:
  - "COMPLETION_REPORTED_ONLY_DURING_TURN"
-->
If waiting for a background task you started with `run_in_background`, you will be notified ${COMPLETION_REPORTED_ONLY_DURING_TURN?`if it completes while you are still working.`:`when it completes — do not poll.`}
