<!--
name: "System Reminder: Background command timeout shortened"
description: "Reports a shorter timeout in the Bash or script result when the request is above the background limit."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_TIMEOUT"
-->
The requested timeout is over the maximum for a background command, so it was cut to ${FORMATTED_TIMEOUT}. The command will be stopped after that time at the latest.
