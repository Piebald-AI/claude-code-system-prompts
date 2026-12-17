<!--
name: "System Reminder: ExitWorktree removed the worktree but kept its branch"
description: "Reports successful worktree removal alongside branch deletion failure and tells Claude to report the remaining branch rather than try deleting it again."
ccVersion: "2.1.350"
variables:
  - "WORKTREE_PATH"
  - "DISCARDED_CHANGES_NOTICE"
  - "BRANCH_NAME"
  - "SERVER_CHANGESET_NOTICE"
  - "MOD_NOTICE"
  - "DIRECTORY_RESTORATION_MESSAGE"
  - "SANDBOX_NOTICE"
-->
Exited and removed worktree at ${WORKTREE_PATH}.${DISCARDED_CHANGES_NOTICE} Branch ${BRANCH_NAME} was not deleted: git failed, or Claude Code refused the delete as unsafe. Its commits remain. Tell the user rather than deleting it yourself: after a refusal, deleting it with git could write outside the repository.${SERVER_CHANGESET_NOTICE}${MOD_NOTICE} ${DIRECTORY_RESTORATION_MESSAGE}${SANDBOX_NOTICE}
