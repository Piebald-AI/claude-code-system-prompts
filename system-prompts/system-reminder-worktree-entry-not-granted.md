<!--
name: "System Reminder: Worktree entry not granted"
description: "Explains how to proceed when a worktree is outside the folders the session can enter."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_WORKTREE_PATH"
-->
No worktree was entered: this session wasn't given the worktree at ${FORMATTED_WORKTREE_PATH}, and the user hasn't agreed to enter it. If this session made it, enter it by its name instead. Otherwise tell the user. They can add that folder (/add-dir, or --add-dir at launch), or start a session there.
