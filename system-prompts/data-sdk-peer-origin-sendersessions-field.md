<!--
name: "Data: SDK peer origin senderSessions field"
description: "Describes the session IDs Claude Desktop can give to the receiving CLI for a peer message."
ccVersion: "2.1.350"
-->
@internal The Claude Code sessions that the sender's words come from, as Claude Desktop states them on local stdin: 1 to 64 entries, each a lower-case UUID or null for one that it cannot name. Never set on an origin that the CLI emits (docs/desktop-host-contract.md, D139e).
