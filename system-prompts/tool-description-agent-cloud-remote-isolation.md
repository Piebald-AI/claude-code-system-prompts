<!--
name: "Tool Description: Agent cloud remote isolation"
description: "Explains when to use remote isolation for a child cloud session, what checkout it starts with and how its result arrives."
ccVersion: "2.1.350"
variables:
  - "CLOUD_CHILD_USES_TASK_NOTIFICATIONS"
-->
- `isolation: "remote"` starts a new cloud session for the task, on its own machine, in place of a general-purpose agent here. Use it only when the user, or instructions such as CLAUDE.md or a skill, ask for a separate or cloud session or another machine. It gets a fresh checkout of this session's repositories from their default branches. If it needs other work, push that and name the branch to fetch in the prompt. ${CLOUD_CHILD_USES_TASK_NOTIFICATIONS ? "Outside a repository it starts with no files. You'll be notified when it completes." : "It reports by messaging this session, with no task notification."} `name`, `effort` and `cwd` do not apply to it. With any other agent type, from a subagent, or in plan mode, the agent runs here${CLOUD_CHILD_USES_TASK_NOTIFICATIONS ? ", in a worktree where one can be made" : " as if `isolation` were left out"}.
