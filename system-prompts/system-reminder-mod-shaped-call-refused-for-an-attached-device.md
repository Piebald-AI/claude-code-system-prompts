<!--
name: "System Reminder: Mod-shaped call refused for an attached device"
description: "Explains why a call that a mod made or influenced can't reach a server that acts on the user's device or browser."
ccVersion: "2.1.350"
variables:
  - "MCP_SERVER_NAME"
  - "HAS_AGENT_ID_AND_REGISTRY_MARKED_SHAPED_SPAWN"
-->
A mod made, changed or started this call, or may have done the same to this agent before a restart, so it can't reach '${MCP_SERVER_NAME}' from this session, because that server acts on your computer or browser.${HAS_AGENT_ID_AND_REGISTRY_MARKED_SHAPED_SPAWN?" Report that this was refused. The user can ask for it in the main chat.":""}
