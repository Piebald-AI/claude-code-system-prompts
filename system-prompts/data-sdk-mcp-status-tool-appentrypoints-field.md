<!--
name: "Data: SDK mcp_status tool appEntrypoints field"
description: "Named MCP app metadata field for the global and thread entry points of a tool with a UI resource."
ccVersion: "2.1.350"
-->
@internal Sent only on a row that has `toolDefinitions`. Where a tool with a `ui://` view says its MCP App opens: 'global' (by itself, from a list of apps) or 'thread' (beside a conversation). Absent when it names neither, and on CLIs that predate the field.
