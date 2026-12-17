<!--
name: "Data: SDK MCP Status with_config_errors Field"
description: "Named field in the mcp_status control request. Describes when to reparse configs and include errors."
ccVersion: "2.1.350"
-->
@internal When true, the CLI parses the MCP configs again and the reply has `configErrors`. Ignored where the reply may leave this machine, and by CLIs that predate the field.
