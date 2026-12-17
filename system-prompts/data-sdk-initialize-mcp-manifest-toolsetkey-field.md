<!--
name: "Data: SDK Initialize MCP Manifest toolSetKey Field"
description: "Field on an SDK MCP server manifest inside initialize, associated with replacesTools."
ccVersion: "2.1.350"
-->
@internal Used only with replacesTools. An opaque value that the host gives to lists that may extend one another. A list with a key can apply at once, also in a running turn, if the marked list that the server's tools came from is empty, or has the same key and all its tools are in the new list, unchanged and in the same order. If another list already waits for the next turn, the new list waits in its place. The limits and failures are those of a tools/list_changed re-list. Lists with different keys are not equal, even if their tools are. A CLI that predates the member ignores it.
