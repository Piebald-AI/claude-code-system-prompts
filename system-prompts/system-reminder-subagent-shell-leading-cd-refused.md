<!--
name: "System Reminder: Subagent shell leading cd refused"
description: "Explains that a leading cd can't move a subagent's shell out of its current worktree, and when the agent can request the session worktree instead."
ccVersion: "2.1.350"
variables:
  - "CAN_MOVE_TO_SESSION_WORKTREE"
  - "WORKTREE_ENTRY_TOOL_NAME"
-->
This subagent's commands start in its own working directory however they are written, so a leading `cd` is refused too. ${CAN_MOVE_TO_SESSION_WORKTREE?`Call ${WORKTREE_ENTRY_TOOL_NAME} with \`path\` set to the session's worktree to move this subagent there. If you lack that tool or it fails, tell`:"Tell"} your caller that the shell work is left for the main session, or for a subagent that the main session starts. For file tools, use absolute paths inside the session's worktree.
