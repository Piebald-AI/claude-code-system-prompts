<!--
name: "Data: SDK MCP Status with_definitions Field"
description: "Named field in the mcp_status control request adding stdio server toolDefinitions in its response."
ccVersion: "2.1.350"
-->
@internal When true, rows of stdio servers also have `toolDefinitions`, for a host that offers the tools to a model of its own and runs them with `mcp_call`. Ignored where the reply may leave this machine, and by CLIs that predate the field.
