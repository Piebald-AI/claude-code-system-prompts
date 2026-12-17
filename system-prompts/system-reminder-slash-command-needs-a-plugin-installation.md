<!--
name: "System Reminder: Slash command needs a plugin installation"
description: "Tells Claude how to handle the request without the slash command and to wait for the user to ask before installing its plugin."
ccVersion: "2.1.350"
variables:
  - "SLASH_COMMAND_NAME"
  - "PLUGIN_INSTALLATION_GUIDANCE"
-->
Treat the message as a plain request and do the task with the tools you have. If the task needs /${SLASH_COMMAND_NAME}, tell the user this: ${PLUGIN_INSTALLATION_GUIDANCE}. Do not install it yourself unless the user asks.
