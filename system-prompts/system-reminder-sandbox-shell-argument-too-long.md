<!--
name: "System Reminder: Sandbox shell argument too long"
description: "Tells Claude to split a command that couldn't be passed through the shell sandbox."
ccVersion: "2.1.350"
variables:
  - "HAS_SINGLE_QUOTES"
  - "FORMATTED_COMMAND_BYTES"
-->
${HAS_SINGLE_QUOTES ? "The sandbox quotes the command, and each single quote in it grows many times over: " : "The sandbox passes the command as one argument: "}the command itself is ${FORMATTED_COMMAND_BYTES}, and no part of it ran. Send it as several shorter commands, or put long text, such as a script, in a file first.
