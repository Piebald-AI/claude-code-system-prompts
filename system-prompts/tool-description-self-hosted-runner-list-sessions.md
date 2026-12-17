<!--
name: "Tool Description: Self-hosted runner list sessions"
description: "Describes listing queued or assigned sessions with failure and spawn details."
ccVersion: "2.1.350"
-->
List sessions queued/assigned in a self-hosted environment (status, failure_log[], excluded_runner_ids, spawn_attempt, spawn_last_error).
The result includes an `equivalent.ui` string with the Admin-UI path. Surface it to the operator so they can repeat the action without you.
Auth: handled internally via the operator's `claude auth login` OAuth session — secrets never enter the conversation.
