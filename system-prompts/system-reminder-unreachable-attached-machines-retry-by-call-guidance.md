<!--
name: "System Reminder: Unreachable attached machines retry-by-call guidance"
description: "Shared tail explaining that a call is the only way to learn an unreachable machine is back, so make one only when the user says so, then stop calling it and never sleep, poll, loop, or schedule a wait"
ccVersion: "2.1.350"
variables:
  - "IS_SINGLE_OFFLINE_MACHINE"
-->
is the only way to learn ${IS_SINGLE_OFFLINE_MACHINE ? "it is" : "they are"} back, so make one only when the user says so or asks you to try again; if that fails, tell the user and stop calling ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}. Do not sleep, poll, loop or schedule a wait for ${IS_SINGLE_OFFLINE_MACHINE ? "it" : "them"}; if the user asks you to wait, say you cannot and ask them to tell you when ${IS_SINGLE_OFFLINE_MACHINE ? "it is" : "they are"} back.
