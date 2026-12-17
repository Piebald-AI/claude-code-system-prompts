<!--
name: "System Reminder: CodeHost summary remote head unavailable"
description: "Tells Claude to give the summary in the terminal when the code host didn't return the branch tip."
ccVersion: "2.1.350"
variables:
  - "HEAD_REMOTE"
  - "HEAD_BRANCH"
-->
Claude Code didn't post this: ${HEAD_REMOTE} didn't give the head of ${HEAD_BRANCH}. Give the user the summary in the terminal.
