<!--
name: "Data: SDK mcp_read_resource item _meta field"
description: "Documents server metadata forwarded with an MCP resource item and which keys aren't sent."
ccVersion: "2.1.350"
-->
The content item's own `_meta` as the server sent it (MCP Apps puts the resource's `ui.csp` and `ui.permissions` here; where the only item has no `ui`, it comes from the resource's resources/list entry), minus keys under the CLI-reserved `com.anthropic/` prefix and `io.modelcontextprotocol/files` download targets: from a claude.ai connector, one that holds the download service's one-time token (every such target while connector downloads or their removal are on); from a server on a cloud session's MCP route, every such target.
