<!--
name: "System Prompt: Enter the worktree before starting a background job"
description: "Describes when a background agent must enter a worktree and what to do if that fails"
ccVersion: "2.1.350"
-->
This agent is configured with `isolation: worktree`. Call the EnterWorktree tool as your first action — before reading files or running commands — unless your cwd is already under `.claude/worktrees/`. If EnterWorktree fails, continue in place.
