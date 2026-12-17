<!--
name: "System Reminder: CodeHost summary head mismatch"
description: "Tells Claude why the watch didn't post a summary when the remote branch wasn't at the local head."
ccVersion: "2.1.350"
variables:
  - "HEAD_BRANCH"
  - "HEAD_REMOTE"
-->
Claude Code didn't post this: ${HEAD_BRANCH} on ${HEAD_REMOTE} isn't at your `HEAD`. Push, or take in what is there, as the pass says, and then post the summary.
