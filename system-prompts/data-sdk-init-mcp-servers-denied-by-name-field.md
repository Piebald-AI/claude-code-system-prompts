<!--
name: "Data: SDK init mcp_servers_denied_by_name field"
description: "Lists MCP servers from user, project, or local settings that the desktop app rejects by name"
ccVersion: "2.1.333"
-->
@internal Only in a session that Claude Desktop's Code tab itself started: the MCP servers in user, project or local config that the app's own `deniedMcpServers` refuses by name, that no other settings source names, and that policy would admit under a name on no list. No plugin's server, and none that is switched off. Another scope's server can run under the same name. Read at start and at each later re-read of the plugins' servers (a reload, a sync, `set_cwd`, `claim_session`). Omitted when there is nothing to list, on any transport that stores its frames, from the init sent over the Remote Control bridge, and on CLIs that predate the field.
