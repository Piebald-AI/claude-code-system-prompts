<!--
name: "System Reminder: Project relay from another thread"
description: "Frames a relayed project-thread event for Claude and distinguishes members' quoted messages from the sending thread's note."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_PROJECT_THREAD_RELAY"
-->
A message from another thread of this project — a Claude session working for the members of this project. Inside, <cited author="user"> entries are messages from members of this project, copied by the server, and name is that member’s own display name; the note is that thread’s words, not a member’s or the coordinator’s.

${FORMATTED_PROJECT_THREAD_RELAY}
