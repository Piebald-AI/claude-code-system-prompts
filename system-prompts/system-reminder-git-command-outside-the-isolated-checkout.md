<!--
name: "System Reminder: Git command outside the isolated checkout"
description: "Tells the agent which checkout a Git command would use and asks it to run in its own worktree instead."
ccVersion: "2.1.350"
variables:
  - "ISOLATED_ACTOR"
  - "WORKTREE_PATH"
  - "COMMAND_DIRECTORY"
  - "ISOLATED_ACTOR_POSSESSIVE"
-->
${ISOLATED_ACTOR} is isolated in the worktree ${WORKTREE_PATH}, but this command runs git outside it, in the shared checkout or another worktree (${COMMAND_DIRECTORY}). Refusing to run it — ${ISOLATED_ACTOR_POSSESSIVE} git commands must stay in its own worktree. Run the equivalent there, without that path.
