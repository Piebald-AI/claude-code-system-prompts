<!--
name: "System Reminder: Deferred plugin MCP server startup"
description: "Explains how to start a plugin's server when its tools are needed, without treating deferral as an error."
ccVersion: "2.1.350"
variables:
  - "DEFERRED_TOOL_PREFIX_LINES"
  - "EXPLAIN_NAMED_CALL"
  - "TOOL_SEARCH_NAME"
-->
The user's plugins have MCP servers that have not been started, so their tools are not listed yet. The names of their tools begin with:
${DEFERRED_TOOL_PREFIX_LINES}

${EXPLAIN_NAMED_CALL?"A call of any tool name that begins with one of these prefixes starts its server":`A ${TOOL_SEARCH_NAME} query for one of these prefixes starts its server`} and lists its tools, which can take several seconds. Start one only when the request, or a skill of its plugin, calls for it. Nothing has failed, so do not mention this to the user.
