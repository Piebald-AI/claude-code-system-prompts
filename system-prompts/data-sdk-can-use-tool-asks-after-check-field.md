<!--
name: "Data: SDK can_use_tool asks_after_check field"
description: "Marks a tool that still prompts after passing auto mode's check because its device relay metadata requires it."
ccVersion: "2.1.350"
-->
@internal Set when auto mode allowed the call and only the mark on the tool made it an ask: claude.ai's device relay lists the tool with _meta "anthropic/asksAfterCheck": true. Without the mark the call would have run with nobody asked. Such a request gives no reason. A host may allow it with no person only as docs/desktop-host-contract.md, D817, says.
