<!--
name: "System Reminder: Skill may belong to unloaded plugins"
description: "Tells Claude to distinguish a plugin load failure from an uninstalled skill when it can't identify the plugin by name."
ccVersion: "2.1.350"
variables:
  - "UNLOADED_PLUGIN_COUNT"
  - "PLUGIN_NAMES_AND_FAILURES"
-->
${UNLOADED_PLUGIN_COUNT === 1 ? `1 plugin did not load in this session (${PLUGIN_NAMES_AND_FAILURES}); if this skill belongs to it` : `${UNLOADED_PLUGIN_COUNT} plugins did not load in this session (${PLUGIN_NAMES_AND_FAILURES}); if this skill belongs to one of them`}, tell the user its plugin has not loaded here, not that the skill is not installed.
