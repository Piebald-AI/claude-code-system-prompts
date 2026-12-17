<!--
name: "Data: SDK UI drawing unhooked_tools field"
description: "Named UI drawing result field relaying the current unhooked list from ui_attach. This is the drawing schema's description, not the shorter event variant also in the pool."
ccVersion: "2.1.350"
-->
@internal The list the `ui_attach` answer carries under this name, as it stands now, replacing the last one sent. Sent to `desktop` over the remote transport on a `ToolUse`, `ToolResult` or `ToolGroup` answer; absent there, no list stands.
