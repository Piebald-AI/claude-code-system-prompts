<!--
name: "System Reminder: Reserved-address MCP server refusal"
description: "Lists MCP servers refused for reserved addresses and explains that retries cannot resolve the refusal"
ccVersion: "2.1.350"
variables:
  - "REFUSED_MCP_SERVER_LIST"
  - "REFUSED_MCP_SERVER_OVERFLOW_COUNT"
-->
The following MCP servers are configured, but Claude Code itself refuses them because it reserves their address for its own use. Their tools are unavailable for this session:
${REFUSED_MCP_SERVER_LIST}${REFUSED_MCP_SERVER_OVERFLOW_COUNT > 0 ? `
…and ${REFUSED_MCP_SERVER_OVERFLOW_COUNT} more` : ""}

This is not a connection failure or an administrator's setting, so retrying will not help. If the user's request depends on one of these servers, tell them that Claude Code refuses the entry, and that whoever added it can remove it or change its address. If the refusal looks like a mistake, they can report the issue at https://github.com/anthropics/claude-code/issues.
