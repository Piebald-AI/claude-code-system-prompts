<!--
name: "System Reminder: User stopped one command under memory pressure"
description: "Explains that the user stopped this command and reports how much memory it was using."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_MEMORY_USAGE_GB"
-->
The user stopped this command because the computer was almost out of memory. It was using ${FORMATTED_MEMORY_USAGE_GB} GB.
