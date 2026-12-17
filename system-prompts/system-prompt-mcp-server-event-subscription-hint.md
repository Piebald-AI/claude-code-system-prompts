<!--
name: "System Prompt: MCP server event subscription hint"
description: "Tells Claude to use McpEvents instead of polling a server and to load the tool through ToolSearch when needed."
ccVersion: "2.1.350"
-->
This server may be able to tell you when something happens, in place of polling its tools. McpEvents lists the event types it offers and subscribes to one. If it is a deferred tool, load it with ToolSearch first.
