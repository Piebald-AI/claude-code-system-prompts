<!--
name: "Data: SDK Initialize MCP Manifest appliesAtOnce Field"
description: "Field alongside toolSetKey on an MCP manifest inside initialize, controlling when a replacement list takes effect."
ccVersion: "2.1.350"
-->
@internal Used only with replacesTools, by a host that gives a new process the tools of the turn that it takes over. The list does not wait for the next turn, and it is kept if it comes while the server connects. The limits and failures are those of a tools/list_changed re-list. A CLI that predates the member ignores it.
