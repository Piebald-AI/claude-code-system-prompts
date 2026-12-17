<!--
name: "Data: SDK UI attach unhooked_tools field"
description: "Tells the desktop client which tool rows it can draw without matching a currently loaded plugin render hook. Present in both builds."
ccVersion: "2.1.350"
-->
@internal The session's tools, except those an MCP server provides, whose `ToolUse`, `ToolResult` and `ToolGroup` rows no loaded plugin's `ui.render` hook can match now on the `desktop` surface, which alone is told: it may draw such a row, or a group of such calls alone, as its own. A plugin can load with no notice, so after some seconds ask again with `tools_only`. Sent with `unhooked`, where a plugin hooks one of these rows. If absent, the surface asks as before.
