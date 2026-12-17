<!--
name: "System Reminder: User stopped several commands under memory pressure"
description: "Explains that the user stopped a group of commands that included this one and reports the group's memory use."
ccVersion: "2.1.350"
variables:
  - "STOPPED_COMMAND_COUNT"
  - "FORMATTED_MEMORY_USAGE_GB"
-->
The user stopped ${STOPPED_COMMAND_COUNT} commands, this one among them, because the computer was almost out of memory. They were using ${FORMATTED_MEMORY_USAGE_GB} GB.
