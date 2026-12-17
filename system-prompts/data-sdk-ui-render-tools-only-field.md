<!--
name: "Data: SDK ui_render tools_only field"
description: "Describes the narrow desktop ui_render request that asks about unhooked tools without running a rendering hook."
ccVersion: "2.1.350"
-->
@internal On a `ToolUse`, `ToolResult` or `ToolGroup` ask from `desktop` over the remote transport: no hook runs, and the answer is read for `hooked` and `unhooked_tools` alone, so `props` may be empty. Only for a CLI that has sent `unhooked_tools`.
