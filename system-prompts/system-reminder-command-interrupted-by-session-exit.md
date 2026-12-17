<!--
name: "System Reminder: Command Interrupted by Session Exit"
description: "Returned for an interrupted command whose stop cause is session_exit, with exit-code and partial-work guidance."
ccVersion: "2.1.350"
-->
This command was cut off: it was killed while Claude Code was shutting down, so any exit code comes from the kill, not from the command. It will not be rerun automatically and may be half done. Check what it completed before you continue or rerun it. If it could have brought the machine down, for example by using too much memory, do the work another way.
