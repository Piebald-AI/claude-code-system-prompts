<!--
name: "System Reminder: Unreachable attached machines (return noted)"
description: "Tells the agent not to check on unreachable machines because a later copy of the note will say when they reconnect, to call one only then or when the user asks, and to say what is waiting if the turn ends"
ccVersion: "2.1.350"
variables:
  - "UNREACHABLE_MACHINES_NOTICE"
  - "IS_SINGLE_OFFLINE_MACHINE"
-->
${UNREACHABLE_MACHINES_NOTICE} You do not need to check on ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}: when ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "one"} reconnects, a later copy of this note says so. Call ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "one"} only then, or when the user says it is back or asks you to try again; if that fails, tell the user and stop calling it. Do not sleep, poll, loop or schedule a wait for ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}. If you end the turn with work still waiting on ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}, tell the user what is waiting and that a message from ${IS_SINGLE_OFFLINE_MACHINE ? "them once it" : "the user once one"} is back will pick it up.
