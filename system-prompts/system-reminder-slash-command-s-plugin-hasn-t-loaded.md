<!--
name: "System Reminder: Slash command's plugin hasn't loaded"
description: "Tells Claude to treat an unavailable slash command as a regular request and explain when the plugin needs to be loaded instead of installed."
ccVersion: "2.1.350"
variables:
  - "SLASH_COMMAND_NAME"
  - "PLUGIN_DISPLAY_NAME"
  - "OPTIONAL_RELOAD_PLUGINS_HINT"
-->
Treat the message as a plain request and do the task with the tools you have. If the task needs /${SLASH_COMMAND_NAME}, tell the user the plugin ${PLUGIN_DISPLAY_NAME} has not loaded in this session${OPTIONAL_RELOAD_PLUGINS_HINT}. Do not say the command is not installed, and do not give steps to install that plugin.
