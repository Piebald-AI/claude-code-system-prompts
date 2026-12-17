<!--
name: "System Reminder: Git update-ref on a shared branch refused"
description: "Tells the isolated agent why it can't update a shared branch ref directly."
ccVersion: "2.1.350"
variables:
  - "ISOLATED_ACTOR"
  - "WORKTREE_PATH"
-->
${ISOLATED_ACTOR} is isolated in the worktree ${WORKTREE_PATH}, but this command runs git update-ref on a branch, which can move the one that the user's own checkout is on. Refusing to run it. To change this worktree's own branch use git commit, git reset or git rebase. To keep a commit, use git branch <new-branch> <commit>. Leave the user's branches as they are, even to undo a mistake. If the task needs one moved, say so when you report back.
