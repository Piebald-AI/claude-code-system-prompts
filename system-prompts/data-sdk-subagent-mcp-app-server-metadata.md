<!--
name: "Data: SDK subagent MCP App server metadata"
description: "Identifies which MCP server actually answered a subagent's call that opens an app, when the host can verify the result's origin"
ccVersion: "2.1.336"
-->
@internal On a subagent's result of a tool that opens an MCP App: the server that ran the call, read off the tool that ran. The tool's name does not show this, because an agent's file can define a server under another server's name. Such a server's source is agent, or plugin where a plugin's agent brought it. The source dynamic says that the server came with --mcp-config, with mcp_set_servers or from Claude Code itself, and not which connector it is: a host checks that elsewhere. Absent where a hook or a plugin answered the call or changed its result, for a failed or declined call, one that moved to the background, one from a script or on another machine, on a message read from a session file or another frame, and from older builds. A host reads absence as not known, and takes the member only from a row that it knows to be this process's, since a client can post rows too.
