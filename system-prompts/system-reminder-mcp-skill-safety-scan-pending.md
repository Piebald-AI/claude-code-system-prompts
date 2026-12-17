<!--
name: "System Reminder: MCP skill safety scan pending"
description: "Tells Claude that the MCP skill wasn't loaded because its scan isn't finished, and that it can retry later or continue without it."
ccVersion: "2.1.350"
variables:
  - "SKILL_NAME"
  - "MCP_SERVER_NAME"
-->
The skill "${SKILL_NAME}" from MCP server "${MCP_SERVER_NAME}" was not loaded, because Anthropic's safety scan of this skill has no result yet. Try invoking it again in a minute. If a few tries give the same answer, continue without the skill.
