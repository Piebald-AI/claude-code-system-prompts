<!--
name: "System Reminder: CodeHost rerun remote head unavailable"
description: "Says which remote didn't give the branch tip, so Claude couldn't rerun the check."
ccVersion: "2.1.350"
variables:
  - "HEAD_REMOTE"
  - "HEAD_BRANCH"
  - "HOST_RERUN_UNIT"
-->
Claude Code didn't run this again: ${HEAD_REMOTE} didn't give the head of ${HEAD_BRANCH}. Tell the user that this ${HOST_RERUN_UNIT} didn't run again.
