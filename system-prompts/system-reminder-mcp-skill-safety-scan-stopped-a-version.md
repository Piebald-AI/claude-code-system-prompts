<!--
name: "System Reminder: MCP skill safety scan stopped a version"
description: "Tells Claude why it can't load this version and says to tell the MCP server's owner rather than retry immediately."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "MCP_SERVER_NAME"
  - "CONTENT_HASH_SUFFIX"
-->
The skill "${SKILL_NAME}" from MCP server "${MCP_SERVER_NAME}" was not loaded, because Anthropic's safety scan stopped this version of it${CONTENT_HASH_SUFFIX}. Retrying now will not help. Tell the server's owner.
