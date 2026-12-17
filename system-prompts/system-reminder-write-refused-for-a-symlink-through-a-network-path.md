<!--
name: "System Reminder: Write refused for a symlink through a network path"
description: "Tells the assistant why it couldn't write through the symbolic link and asks it to identify the real destination."
ccVersion: "2.1.350"
variables:
  - "FORMATTED_REQUESTED_PATH"
-->
Refusing to write ${FORMATTED_REQUESTED_PATH}: a symbolic link on this path points through what looks like a network path with "." or ".." in it, so Claude Code can't tell where the file would land. Find where the link really leads and write to that path.
