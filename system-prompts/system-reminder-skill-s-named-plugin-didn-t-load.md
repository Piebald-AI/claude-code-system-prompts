<!--
name: "System Reminder: Skill's named plugin didn't load"
description: "Tells Claude to name the unavailable plugin and explain that the loader's failure doesn't show the skill is missing."
ccVersion: "2.1.350"
variables:
  - "PLUGIN_NAME"
  - "LOAD_FAILURE_CATEGORY"
-->
The plugin "${PLUGIN_NAME}" did not load in this session (${LOAD_FAILURE_CATEGORY}): tell the user the plugin has not loaded here, not that the skill is not installed.
