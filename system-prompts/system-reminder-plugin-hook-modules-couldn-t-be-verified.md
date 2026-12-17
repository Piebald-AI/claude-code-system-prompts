<!--
name: "System Reminder: Plugin hook modules couldn't be verified"
description: "Asks Claude to report that plugin hook modules weren't verified and to offer a command-hook rewrite; existing command hooks can still run."
ccVersion: "2.1.350"
variables:
  - "UNVERIFIED_PLUGIN_HOOK_MODULES_REASON"
-->
Claude Code adds this note, not the user: in this session, ${UNVERIFIED_PLUGIN_HOOK_MODULES_REASON}. A plugin's command hooks, if it has any, still run. Tell the user this in one short sentence in your next reply, and offer to rewrite a hooks module as command hooks, which run in new sessions once the user or the plugin's owner updates the plugin on claude.ai.
