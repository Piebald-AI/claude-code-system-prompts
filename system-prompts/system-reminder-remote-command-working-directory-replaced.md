<!--
name: "System Reminder: Remote command working directory replaced"
description: "Explains why a remote command didn't run and which folder the next command uses instead."
ccVersion: "2.1.350"
variables:
  - "PREVIOUS_WORKING_DIRECTORY"
  - "SESSION_LAUNCH_DIRECTORY"
-->
${PREVIOUS_WORKING_DIRECTORY} was removed or replaced, so this command was not run. The next one starts in ${SESSION_LAUNCH_DIRECTORY}. Send it again if it still makes sense there.
