<!--
name: "Data: SDK mcp_set_servers connect_in_background field"
description: "Describes returning pending MCP connections and waiting on them before a turn when required"
ccVersion: "2.1.333"
-->
@internal When true, the answer does not wait for the servers to connect: it names them under pending, and mcp_status tells how each one ends. The next turn waits for them until 5 seconds after the last such answer. That wait happens once in a process. If a hook that can block, or the permission prompt tool, runs on a server that the request names, the answer waits for every server that the request starts, as it does without this field. So it does if the request names more stdio servers than are started at once, or a server whose tool names could be those of another server that the session has. While a server of such a request connects, each turn also waits for a connecting server, named or not, that such a hook or tool runs on. Not for a run that nobody attends: its first turn may be its only one. An older CLI, and a cloud session, ignore it: their answer has no pending key.
