<!--
name: "Tool Parameter: Agent desktop Git worktree isolation"
description: "Describes Git worktree isolation and the desktop background session alternative for Agent."
ccVersion: "2.1.350"
-->
Isolation mode. "worktree" creates a temporary git worktree so the agent works on an isolated copy of the repo. "remote" launches the agent in a separate session of the app, on this machine (always runs in background; availability is gated).
