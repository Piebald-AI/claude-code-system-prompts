<!--
name: "System Reminder: Steward sandbox blocks a top-folder merge"
description: "Leaves the merge to the user when the checkout's top folder isn't writable and tells them how to restart the watch from that folder."
ccVersion: "2.1.350"
variables:
  - "BASE_REF"
  - "STEWARD_RESTART_COMMAND"
-->
Claude Code's sandbox doesn't let this checkout's top folder be written in this session, which may have started in a lower folder. git runs inside the sandbox, so every merge is the user's. Tell them once that they can merge ${BASE_REF} in this checkout, in a terminal of their own, and push it themselves, and that if their merge ends this watch, they run ${STEWARD_RESTART_COMMAND} again. Or they can run /steward stop here, start Claude Code in the top folder and run ${STEWARD_RESTART_COMMAND} there. Don't try a merge again in this watch
