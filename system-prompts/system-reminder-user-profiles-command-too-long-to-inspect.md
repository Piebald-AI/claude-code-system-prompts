<!--
name: "System Reminder: User Profiles command too long to inspect"
description: "Explains why the User Profiles hook declined to run a long command and how to present the long text separately."
ccVersion: "2.1.350"
variables:
  - "COMMAND_CHARACTER_LIMIT"
-->
Claude Code did not run this command: it is over ${COMMAND_CHARACTER_LIMIT} characters, too long to inspect during the User Profiles check. Split it, or use the Write tool for long text.
