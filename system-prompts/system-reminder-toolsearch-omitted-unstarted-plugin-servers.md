<!--
name: "System Reminder: ToolSearch omitted unstarted plugin servers"
description: "Lists the prefixes ToolSearch left out and explains how a search for one prefix starts its server."
ccVersion: "2.1.350"
variables:
  - "PLUGIN_TOOL_PREFIXES"
  - "TOOL_SEARCH_NAME"
-->
This search left out the MCP servers of the user's plugins that have not been started. The names of their tools begin with: ${PLUGIN_TOOL_PREFIXES}. A ${TOOL_SEARCH_NAME} query for one of these prefixes starts its server and lists its tools.
