<!--
name: "Tool Parameter: Agent desktop isolation with version control support"
description: "Describes how Agent handles worktree and desktop remote isolation when its schema supports more than Git worktrees."
ccVersion: "2.1.350"
-->
Isolation mode. "worktree" keeps the agent's work apart: in a temporary working copy of the project or, where its version control makes none, under its own label in this folder. "remote" launches the agent in a separate session of the app, on this machine (always runs in background; availability is gated).
