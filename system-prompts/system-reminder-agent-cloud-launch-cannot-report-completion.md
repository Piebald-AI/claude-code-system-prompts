<!--
name: "System Reminder: Agent cloud launch cannot report completion"
description: "Tells Claude to send the user to Claude on the web when the parent cannot report the outcome of a cloud launch."
ccVersion: "2.1.350"
variables:
  - "CLOUD_START_REPLY"
-->
A cloud session may have started, but nothing here will say when it ends. Ask the user to look at claude.ai/code.
${CLOUD_START_REPLY}
