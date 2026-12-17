<!--
name: "System Reminder: Hosted session permission rules unreadable"
description: "Reports that a tool didn't run because the cloud session couldn't read its permission rules."
ccVersion: "2.1.350"
variables:
  - "TOOL_NAME"
-->
${TOOL_NAME} didn't run: the cloud environment could not read this session's permission rules. Retrying won't help.
