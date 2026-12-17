<!--
name: "Data: disableMcpEvents setting"
description: "Documents the managed setting that stops MCP event subscriptions and describes organization defaults."
ccVersion: "2.1.350"
-->
When true in managed settings, Claude Code subscribes to no MCP events, and a running subscription ends. On the Team and Enterprise plans MCP events are off unless an administrator turns them on for the organization, or sets this to false where the organization has no such switch. In a user, project or local settings file it has no effect.
