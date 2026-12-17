<!--
name: "Data: SDK user message as_tool_result field"
description: "Describes the flag by which the worker presents the text as a tool result rather than user instructions."
ccVersion: "2.1.350"
-->
@internal True on a message with shouldQuery false: a claude-code-server worker sends the text in its untrusted-document fences to Claude as a tool result.
