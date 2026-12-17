<!--
name: "Data: SDK MCP server manifest replacesTools field"
description: "Queues a replacement tool list for an already connected MCP server to use on the next model turn"
ccVersion: "2.1.350"
-->
@internal For a host that cannot answer a later `tools/list`. If the CLI has already connected this server, toolsListResult replaces the server's tools at the start of the next turn that asks the model; a running turn keeps its tools, except under toolSetKey or appliesAtOnce. Each marked entry drops a list that still waits, and so does a tools/list_changed notification or a new connection of the server. A list is not used if it equals the marked list that the server's tools came from, has nextCursor, was captured under another protocol version, or is too long. Nothing else of initializeResult is read, and the server must have declared the tools capability when it connected. The reply reports the entry as already_connected. The request must pass the same checks as for any other entry (see sdkMcpServerManifestsOrigin). A CLI that predates the member ignores it.
