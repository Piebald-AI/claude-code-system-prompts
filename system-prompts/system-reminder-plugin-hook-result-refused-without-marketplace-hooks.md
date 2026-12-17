<!--
name: "System Reminder: Plugin hook result refused without marketplace hooks"
description: "Tells Claude why a plugin hook could not approve its changed tool input and directs the user to the plugin command."
ccVersion: "2.1.350"
variables:
  - "PLUGIN_LABEL"
-->
The call didn't run. Plugin ${PLUGIN_LABEL} changed the call's input, but its hooks can't approve this call while hooks from its marketplace entry aren't loaded. Retrying won't help. The person can run /plugin for details.
