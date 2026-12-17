<!--
name: "System Reminder: Agent started a desktop child session"
description: "Reports a separate desktop launch and explains how its completion and stop command differ from a background task."
ccVersion: "2.1.350"
variables:
  - "DESKTOP_START_REPLY"
-->
${DESKTOP_START_REPLY}
It runs on this machine, not in the cloud. Its end comes as the app's note, not as a task notification. TaskStop does not stop it: stop_session does.
