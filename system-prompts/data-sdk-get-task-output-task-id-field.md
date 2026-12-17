<!--
name: "Data: SDK Get Task Output task_id Field"
description: "Named field on the get-task-output reply explaining how to match messages to the requested task."
ccVersion: "2.1.350"
-->
The task_id of the request this answers. Clients that share a session can send the same request_id, so if this differs from the task_id you sent, the reply is to another client: drop it. An error reply names no task. Absent on an older CLI.
