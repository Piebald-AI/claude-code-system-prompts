<!--
name: "Tool Description: Agent desktop remote isolation"
description: "Explains when Agent starts a separate background session in the same desktop app and when it falls back to a local worktree."
ccVersion: "2.1.350"
-->
- `isolation: "remote"` runs the task in a separate session of the app, on this machine and in its own worktree where the app can make one (always background). Use it only where you would call start_session with initiation "user_asked". `name`, `effort` and `cwd` do not apply to it. With any other agent type, from a subagent, or in plan mode, the agent runs here, in a worktree where one can be made.
