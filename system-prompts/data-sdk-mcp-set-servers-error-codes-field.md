<!--
name: "Data: SDK mcp_set_servers error_codes field"
description: "Explains per-server errors returned when dynamically managed MCP servers can't connect or be judged by policy."
ccVersion: "2.1.352"
-->
@internal A code for each server in errors whose failure has one: the values of McpServerStatus.error_code (POLICY_BLOCKED also where an MCP allow or deny list refuses the entry, which then has no row), CONNECTOR_LIST_UNREAD (the claude.ai connector list has not been read, so the MCP allow and deny lists could not judge the entry), NAME_TAKEN (Claude Code has a server of its own by that name), MANAGED_SOURCES_ONLY (managed settings keep MCP servers from other sources out of this session) and SESSION_SOURCES_ONLY (this kind of session takes no pushed MCP server). Absent over a transport that stores its frames.
