<!--
name: "System Reminder: Repository worktree needs user consent"
description: "Reports that an operation cannot use the whole repository and tells the user how to provide access."
ccVersion: "2.1.350"
variables:
  - "WORKTREE_OPERATION"
  - "REPOSITORY_PATH"
-->
${WORKTREE_OPERATION}: this session wasn't given the whole repository at ${REPOSITORY_PATH}, and the user hasn't agreed to a worktree of it. Tell the user. They can add its top folder (/add-dir, or --add-dir at launch), or start a session there.
