<!--
name: "Data: SDK initialize cloudHostMcpServers field"
description: "Documents how hosts offer in-process MCP servers to a cloud session and decide which calls can run locally"
ccVersion: "2.1.337"
-->
@internal In-process MCP servers that the host serves to a cloud-hosted session, eight at most, named by a letter and then letters, digits, _ or - (other names are dropped). The client names them to the session and passes on its mcp_message requests; the servers can only answer. The session's machine can send any call with no can_use_tool before it and can claim any mcp_server.source, so the host decides by itself what may run. Every client that serves a name runs its calls. Results are stored with the session. Read only on the initialize that opens the session.
