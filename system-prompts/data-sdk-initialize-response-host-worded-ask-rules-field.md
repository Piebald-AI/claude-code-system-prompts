<!--
name: "Data: SDK initialize response host_worded_ask_rules field"
description: "Tells the desktop host when its own permission wording can appear even when an ask rule also matches the call."
ccVersion: "2.1.350"
-->
@internal Desktop host only: true when a permissionDisplay ask goes to the host's card even though an ask rule matches the same call, so the host may send permissionDisplay for such a call. Absent otherwise. A CLI that sends host_worded_asks without this field refuses that call. This CLI still refuses the call when its own permission check asks for another reason or gives none, when an MCP server pushed the rule, or when the check didn't finish.
