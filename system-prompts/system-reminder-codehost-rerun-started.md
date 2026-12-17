<!--
name: "System Reminder: CodeHost rerun started"
description: "Confirms a CI rerun and says when the watch will wake Claude again."
ccVersion: "2.1.350"
variables:
  - "IS_GITLAB"
-->
It runs again, started as the user. Count it as running. Claude Code wakes you if it fails again, or once ${IS_GITLAB ? "the pipeline passes" : "every check has passed"}.
