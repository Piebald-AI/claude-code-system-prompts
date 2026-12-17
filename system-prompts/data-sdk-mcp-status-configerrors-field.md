<!--
name: "Data: SDK MCP status configErrors field"
description: "Explains which configuration errors accompany an MCP status response when the host asks for them."
ccVersion: "2.1.350"
-->
@internal Sent only for `with_config_errors`. One line for each project, local or user config that cannot be parsed, and for each invalid entry that has no row in `mcpServers`. A line quotes paths and names from the config, so show it as plain text.
