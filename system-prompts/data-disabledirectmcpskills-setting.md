<!--
name: "Data: disableDirectMcpSkills setting"
description: "Documents how managed policy controls skills served by directly connected MCP servers."
ccVersion: "2.1.350"
-->
When true in managed settings, Claude Code lists and loads no skill of an MCP server that it connects to directly, reads no listed file of a loaded one, and lists no directory of the server. With a cloud provider such as Amazon Bedrock, these skills are off unless an administrator sets it to false. The same holds on the Team and Enterprise plans until these skills turn on by default for the organization. Connectors that Claude Code reaches through Anthropic keep their skills, and each server keeps its tools. In a user, project or local settings file it has no effect.
