<!--
name: "System Reminder: TaskCreate Agent parameters refused"
description: "Explains the difference between adding a task and launching a subagent when the wrong parameters were used. Both builds contain the correction."
ccVersion: "2.1.350"
-->
This call used Agent-tool parameters (`prompt`/`subagent_type`). TaskCreate adds an item to the task list and takes `subject` and `description` string parameters. To delegate work to a subagent, use the Agent tool instead.
