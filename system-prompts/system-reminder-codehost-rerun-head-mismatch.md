<!--
name: "System Reminder: CodeHost rerun head mismatch"
description: "Explains why a check isn't rerun when the branch on the host and the checkout point to different commits."
ccVersion: "2.1.350"
variables:
  - "HEAD_BRANCH"
  - "HEAD_REMOTE"
  - "HOST_RERUN_UNIT"
-->
Claude Code didn't run this again: ${HEAD_BRANCH} on ${HEAD_REMOTE} isn't at your `HEAD`, so the ${HOST_RERUN_UNIT} may run other files than you read. Push, or take in what is there, as the pass says, and read the files again first. Tell the user that this ${HOST_RERUN_UNIT} didn't run again, and why, unless you do one of those now.
