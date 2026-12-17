<!--
name: "System Reminder: Unreachable attached machines"
description: "Lists unreachable attached machines and directs completing independent work here, reporting what is waiting, and avoiding substitution or reassignment to other machines"
ccVersion: "2.1.350"
variables:
  - "OFFLINE_MACHINE_NAMES"
  - "IS_SINGLE_OFFLINE_MACHINE"
  - "TASK_TAKES_MACHINES_MCP"
  - "HAS_OTHER_ONLINE_MACHINES"
-->
- Not reachable right now: ${OFFLINE_MACHINE_NAMES}. Do not call ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}. Do everything in the task that ${TASK_TAKES_MACHINES_MCP ? "was not meant for" : "does not need"} ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}, here, in this turn; then, if anything is waiting on ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}, tell the user ${IS_SINGLE_OFFLINE_MACHINE ? "their machine is" : "which machines are"} not answering, what ${IS_SINGLE_OFFLINE_MACHINE ? "its line above says" : "their lines above say"} about why and what brings ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"} back, and exactly what is waiting. Do not stand in for ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"} here${TASK_TAKES_MACHINES_MCP ? " in the cloud unless you asked the user and they agreed" : ""}, and do not stop at "tell me when ${IS_SINGLE_OFFLINE_MACHINE ? "it is" : "they are"} back" while other work remains.${HAS_OTHER_ONLINE_MACHINES ? ` Do not hand ${IS_SINGLE_OFFLINE_MACHINE ? "its" : "their"} work to another machine unless the task belongs there: what is only on ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"} is not on the others.` : ""}
