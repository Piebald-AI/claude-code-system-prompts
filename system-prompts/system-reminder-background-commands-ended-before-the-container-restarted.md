<!--
name: "System Reminder: Background commands ended before the container restarted"
description: "Tells the assistant to read saved output rather than wait for a completion notice that won't arrive."
ccVersion: "2.1.350"
variables:
  - "ENDED_COMMANDS"
-->
These background commands that you started ended before the container running this session was restarted, and no notice of them will arrive: ${ENDED_COMMANDS}. If you need a result, read its output file. Run the command again only if the file is gone.
